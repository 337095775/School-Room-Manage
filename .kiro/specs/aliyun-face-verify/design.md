# 设计文档：本地考务考生登录阿里云人证核验

## 概览

```mermaid
sequenceDiagram
    participant B as 考生浏览器
    participant L as 本地考务
    participant C as 云考务
    participant A as 阿里云

    B->>L: POST /cloud/ks/doLogin（准考证号+身份证后6位）
    L-->>B: needFace=true（会话记「待核验」）
    B->>B: getMetaInfo()
    B->>L: POST /cloud/ks/face/init {metaInfo}
    L->>C: POST /local/v1/face-verify/init
    C->>A: InitFaceVerify(ID_PRO, WEB)
    A-->>C: CertifyId, CertifyUrl
    C-->>L: verifyKey, certifyUrl
    L-->>B: certifyUrl（verifyKey 只留在服务端会话）
    B->>A: 整页跳转 CertifyUrl，刷脸
    A-->>B: 跳回 ReturnUrl = 本地 /cloud/ks/face/return
    loop 每 2 秒
        B->>L: GET /cloud/ks/face/result
        L->>C: GET /local/v1/face-verify/{verifyKey}
        C->>A: DescribeFaceVerify（≥3 秒一次）
    end
    L-->>B: PASSED → 完成登录，跳考试列表
```

### 关键取舍

| 问题 | 选择 | 原因 |
|---|---|---|
| 核验页怎么打开 | 整页跳转到 CertifyUrl，`ReturnUrl` 回本地页面 | 本地考务是内网 http。浏览器只在安全上下文（https 或 localhost）里开放摄像头，http 页面里的 iframe 也不算安全上下文，所以不能用阿里的 iframe 模式。跳到 https 的阿里页面后摄像头可用。 |
| 结果怎么拿 | 云考务调 `DescribeFaceVerify`，本地轮询云考务 | `CallbackUrl` 要求公网 https 且可达，本地不满足，云端也不一定满足；轮询不依赖回调。回调以后可以加。 |
| 云端开关 | 第三方账号「阿里云人证核验」的启用开关 | 按确认结果，企业参数不放开关。 |
| 姓名身份证从哪来 | 云考务 `plan_application` 快照 | 不信任本地上传的身份信息。 |
| 次数统计 | 云考务按 `InitFaceVerify` 成功次数统计 | 阿里按 CertifyId 计费；放在云端，本地重装或换机也不能绕过。 |
| 已通过的复用 | 本地缓存 + 云端兜底 | 本地有通过记录直接放行，断网时已通过的考生不受影响。 |
| 人工放行 | 本地立即生效，异步上传，失败入队重试 | 人工放行正是为异常情况准备的，不能因为断网而放行不了。 |

阿里接口依据：[PC/H5 服务端接入](https://help.aliyun.com/en/id-verification/financial-grade-id-verification/server-side-integration-2)、[错误码](https://help.aliyun.com/en/id-verification/financial-grade-id-verification/error-code-person-verify)。要点：`CertifyUrl` 30 分钟有效且只能用一次；PC 端传 `CertifyUrlType=WEB`；`DescribeFaceVerify` 在用户未完成时返回 `Code=424`；`Passed` 为 `T`/`F`，以它判定结果。

---

## 一、云考务

### 1.1 第三方账号配置

`company_config` 新增键（`scope_type='ENTERPRISE'`，`group_name='第三方'`）：

| 键 | 说明 |
|---|---|
| `thirdparty.aliyunFace.enabled` | 启用开关，boolean |
| `thirdparty.aliyunFace.accessKeyId` | AccessKey ID |
| `thirdparty.aliyunFace.accessKeySecret` | AccessKey Secret，加密 |
| `thirdparty.aliyunFace.sceneId` | 场景 ID，正整数 |
| `thirdparty.aliyunFace.model` | 活体模式，默认 `MOVE_ACTION` |

改动点（全部沿用付呗的写法）：

- `ThirdPartyConfigSaveRequest` 新增 `@NotNull @Valid AliyunFaceConfig aliyunFace`：
  `record AliyunFaceConfig(boolean enabled, @Size(max=128) String accessKeyId, @Valid SecretUpdate accessKeySecret, @Size(max=20) String sceneId, @Size(max=32) String model)`。
- `ThirdPartyConfigVO` 新增对应 record，`accessKeySecret` 为 `SecretStatusVO`。
- `ThirdPartySecretKeys` 新增 `ALIYUN_FACE_ACCESS_KEY_SECRET` 并加入 `ALL`。
- `CompanyEnterpriseDetailService.saveThirdPartyConfig` 先调 `AliyunFaceConfigService.validate` 再 `save` / `saveSecret`；`toThirdPartyVo` 增加映射。
- 新增 `com.ruoyi.plan.face.AliyunFaceConfigService`（ruoyi-company）：
  - `validate(enterpriseId, request)`：启用时 AccessKey ID、Secret（`willHaveSecret`）、SceneId 必填；SceneId 匹配 `[1-9]\d{0,18}`；Model 属于 `LIVENESS, PHOTINUS_LIVENESS, MULTI_ACTION, MULTI_PHOTINUS, MOVE_ACTION, MULTI_FAPTCHA, SILENT_LIVENESS`。
  - `runtime(enterpriseId)` 返回 `AliyunFaceConfig`（`enabled, accessKeyId, accessKeySecret, sceneId, model`，`usable()` = 启用且齐全，`toString()` 掩码 Secret）。

前端 `html/company`：
- `src/api/company.ts`：`ThirdPartyConfigDTO` 增加 `aliyunFace`，保存请求类型同步。
- `ThirdPartyView.vue`：渠道列表加「阿里云人证核验」面板（开关、AccessKey ID、Secret 输入组件沿用现有 `secrets` 三态写法、场景 ID、活体模式下拉）；保存前做与后端一致的必填校验。

### 1.2 阿里 SDK 封装

- 依赖：根 pom `dependencyManagement` 加 `com.aliyun:cloudauth20190307`（版本在实现时取 Maven Central 最新稳定版并固定），`ruoyi-company` 引入。
- `com.ruoyi.plan.face.AliyunFaceClient`（ruoyi-company）：
  - `init(AliyunFaceConfig, InitParams)` → `InitResult(code, message, requestId, certifyId, certifyUrl)`。
  - `describe(AliyunFaceConfig, certifyId)` → `DescribeResult(code, message, requestId, passed, subCode)`。
  - 端点 `cloudauth.cn-shanghai.aliyuncs.com` 主、`cloudauth.cn-beijing.aliyuncs.com` 备；仅在网络异常、HTTP 5xx、`Code=500` 时切备。
  - 连接 / 读取超时各 10 秒。
  - `Client` 按 `accessKeyId + endpoint + secret 摘要` 缓存复用。
  - 不打印请求体（含姓名、身份证），只记 RequestId、Code、SubCode。

`InitFaceVerify` 参数：`SceneId`、`OuterOrderNo`（32 位 UUID 去横线）、`ProductCode=ID_PRO`、`Model`、`CertType=IDENTITY_CARD`、`CertName`、`CertNo`、`MetaInfo`、`ReturnUrl`、`CertifyUrlType=WEB`、`UserId=planCandidateId`。

### 1.3 数据表 `plan_face_verify`

脚本 `deploy/sql/2026-11-16-face-verify.sql`，风格同 `2026-11-12-online-pay-alipay-fubei.sql`，可重复执行。

| 列 | 类型 | 说明 |
|---|---|---|
| `verify_id` | bigint AI PK | |
| `enterprise_id` | char(32) | |
| `plan_id` | varchar(32) | |
| `plan_candidate_id` | bigint | |
| `site_id` | bigint | 发起站点 |
| `login_id` | bigint | 发起的站点账号 |
| `verify_type` | varchar(16) | `ALIYUN` / `MANUAL` |
| `status` | varchar(16) | `PENDING` / `PASSED` / `FAILED` / `EXPIRED` / `ERROR` / `MANUAL` |
| `verify_key` | char(32) NULL | ALIYUN 才有，唯一 |
| `outer_order_no` | char(32) NULL | |
| `certify_id` | varchar(64) NULL | 计费对账用 |
| `sub_code` | varchar(16) NULL | |
| `message` | varchar(500) NULL | 阿里 Message 或失败原因 |
| `operator` | varchar(80) NULL | MANUAL：本地操作账号 |
| `reason` | varchar(200) NULL | MANUAL：放行原因 |
| `request_id` | varchar(64) NULL | MANUAL 幂等号 |
| `expires_at` | datetime NULL | 发起 + 30 分钟 |
| `last_query_at` | datetime NULL | 上次调用 Describe 的时间 |
| `finished_at` | datetime NULL | |
| `create_time` / `update_time` | datetime | DB 默认值 |

索引：`uk_face_verify_key(verify_key)`、`uk_face_request(enterprise_id, request_id)`、`idx_face_candidate(enterprise_id, plan_id, plan_candidate_id)`。CHECK 约束限定 `verify_type`、`status`。

实体 `com.ruoyi.plan.entity.PlanFaceVerify` + `PlanFaceVerifyMapper`，风格同 `PlanCandidate`（不继承 `BaseEntity`，`LocalDateTime`）。

### 1.4 对本地接口（`/local/v1/face-verify`）

控制器 `ruoyi-admin/.../controller/local/LocalFaceVerifyController`，服务 `ruoyi-local/.../service/LocalFaceVerifyService`，请求 record 放 `LocalDataRequests`，返回 record 放 `LocalDataVOs`。鉴权沿用 `X-Local-Token`。

| 方法 | 路径 | 请求 | 返回 |
|---|---|---|---|
| GET | `/face-verify/config` | — | `{enabled}`：该企业是否可用 |
| POST | `/face-verify/init` | `{planId, planCandidateId, metaInfo, returnUrl}` | `{passed, verifyKey, certifyUrl, expiresAt, attemptsUsed, attemptsMax}` |
| GET | `/face-verify/{verifyKey}` | — | `{status, subCode, message, attemptsUsed, attemptsMax}` |
| POST | `/face-verify/manual-pass` | `{planId, planCandidateId, requestId, operator, reason, passedAt}` | `{}` |

**init**（`@Transactional`）
1. `requirePlanBelongsToSite(planId)`；`selectCandidate(enterpriseId, planId, planCandidateId)`，要求 `siteId == principal.siteId` 且 `canAccessRoom(roomId)`，否则「考生不存在或不属于本考核站点」。
2. `runtime(enterpriseId).usable()` 为假 → `ServiceException("云端未配置人证核验信息")`。
3. `SELECT ... FOR UPDATE` 锁 `plan_candidate` 行，串行化同一考生的并发发起。
4. 已有 `PASSED`/`MANUAL` → 返回 `passed=true`。
5. 统计 `verify_type='ALIYUN' AND status<>'ERROR'` 行数，≥3 → `ServiceException("人证核验已达 3 次上限，请联系监考老师人工放行")`。
6. 校验 `metaInfo`（非空、≤8000、合法 JSON）、`returnUrl`（http/https、≤1000、无 userinfo）。
7. 调 `init`。`Code≠200` → 写一行 `ERROR`（不计次），抛「人证核验发起失败：{Message}」（401 改为「考生姓名或身份证号不规范，请联系考务人员」）。
8. 写 `PENDING` 行，`expires_at = now + 30min`，返回。

**查询**
1. 按 `verify_key + enterprise_id + site_id` 查，查不到 → 「核验记录不存在」。
2. 终态直接返回。
3. 超过 `expires_at` → 置 `EXPIRED`。
4. 条件更新 `last_query_at`（`last_query_at IS NULL OR last_query_at < now-3s`），更新 0 行说明 3 秒内已查过，直接返回 `PENDING`。
5. 调 `describe`：`200 + T` → `PASSED`；`200 + F` → `FAILED` 记 `sub_code`；`424/403` → 保持 `PENDING`；`406` → `FAILED`；其他 → 保持 `PENDING` 并 warn。

`SubCode` 的中文提示在本地页面映射（201 姓名身份证不匹配、204 人脸比对不一致、205 活体风险、206 风控拦截等，取自阿里错误码表），云端只透传代码。

**manual-pass**：校验同 init 第 1 步；`(enterprise_id, request_id)` 已存在则直接返回；否则写 `MANUAL` 行。不要求云端第三方账号启用。

---

## 二、本地考务（`html/local_examination`）

### 2.1 数据与参数（追加到 `static/kw_bridge_increment.sql`）

```sql
CREATE TABLE IF NOT EXISTS `kw_face_verify` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `kw_plan_id` varchar(32) NOT NULL,
  `kw_plan_candidate_id` bigint(20) NOT NULL,
  `state` int(1) NOT NULL DEFAULT 0 COMMENT '0 未通过 1 已通过',
  `pass_type` varchar(16) DEFAULT NULL COMMENT 'AUTO / MANUAL',
  `attempts_used` int(11) NOT NULL DEFAULT 0 COMMENT '云端返回的已用次数',
  `last_status` varchar(16) DEFAULT NULL,
  `last_sub_code` varchar(16) DEFAULT NULL,
  `operator` varchar(80) DEFAULT NULL,
  `reason` varchar(200) DEFAULT NULL,
  `request_id` varchar(64) DEFAULT NULL COMMENT '人工放行幂等号',
  `upload_state` int(1) DEFAULT NULL COMMENT '人工放行上传：0 待传 1 已传',
  `passed_at` bigint(20) DEFAULT NULL,
  `update_time` bigint(20) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_kw_face_candidate` (`kw_plan_candidate_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='桥梁-考生人证核验状态';

INSERT IGNORE INTO `system_param` (...) VALUES
  (1, UNIX_TIMESTAMP()*1000, 2, 'SYS_KW_FACE_VERIFY', '考生人证核验', '0',
   '1=考生登录需阿里云人证核验（需考场电脑可上外网并有摄像头），0=关闭');
```

`CloudProperties` 新增 `KEY_FACE_VERIFY`、`isFaceVerifyEnabled()`（仅 `"1"` 为真）、`setFaceVerifyEnabled(boolean)`（写库并 `SystemParamCache.setParam` 刷新缓存）。

### 2.2 `CloudFaceService`（新增，`com.itmc.cloud.service`）

- `cloudConfigured()`：GET `/face-verify/config`，失败返回 null（未知）。
- `localPassed(kwPlanCandidateId)`：查 `kw_face_verify.state=1`。
- `init(KwCandidate, metaInfo, returnUrl)`：POST init；`passed=true` 时写本地通过；否则更新 `attempts_used`，返回 `verifyKey/certifyUrl`。
  - `CloudApiClient` 抛 `UnauthorizedException` → 「本机未连接云考务，无法人证核验，请联系考务人员」。
  - 网络异常 → 同上文案。
  - `CloudApiException` → 原样透传云端 msg（含「云端未配置人证核验信息」「已达 3 次上限」）。
- `poll(KwCandidate, verifyKey)`：GET 查询；`PASSED` 写本地 `state=1, pass_type=AUTO`；其他更新 `last_status/last_sub_code/attempts_used`。
- `manualPass(KwCandidate, reason, operator)`：本地写 `state=1, pass_type=MANUAL, request_id=UUID, upload_state=0`，同步尝试上传；成功置 `upload_state=1`，失败记 `last_error`，留待补传。补传队列就是 `kw_face_verify.upload_state=0`，不另写 `kw_upload_task`；云端 `plan_face_verify` 的 MANUAL 行即审计记录，不再发 `interaction-log`。
- `retryManualPass()`：由 `CloudUploadRetryJob` 每 120 秒调用，补传 `upload_state=0` 的人工放行，无云端会话时跳过。

### 2.3 考生端登录拆分（`CloudKsService` / `CloudKsController`）

`login()` 拆成「身份校验」与「建立登录态 `completeLogin(matched, user, ip)`」两段：

1. 身份校验不变（含失败计数、锁定、账号状态检查）。
2. 若 `isFaceVerifyEnabled()` 且 `!localPassed(matched.kwPlanCandidateId)`：
   - 先注销本浏览器已有登录态（与现在逻辑一致）；
   - 会话写 `KS_FACE_PENDING = {candidateRowId, systemUserId, admissionNo, ip, verifyKey=null, createdAt}`；
   - `doLogin` 返回 `{code:200, needFace:true, realName}`。
3. 否则直接 `completeLogin`，返回 `{code:200}`。

新增考生端接口（`KsSessionInterceptor` 白名单加 `/cloud/ks/face/`；接口内部要求会话有 `KS_FACE_PENDING` 且未超过 30 分钟，否则 401「请重新登录」）：

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/cloud/ks/face/init` | 参数 `metaInfo`。`returnUrl` 由服务端按 `scheme://host:port + contextPath + /cloud/ks/face/return` 拼出（取考生电脑访问时的 Host）。返回 `{certifyUrl}` 或 `{passed:true}`（此时已 `completeLogin`）。 |
| GET | `/cloud/ks/face/return` | 回跳页面 `cloud/ks/face_return.jsp`。 |
| GET | `/cloud/ks/face/result` | 用会话里的 verifyKey 轮询；`PASSED` 时 `completeLogin` 并清除 `KS_FACE_PENDING`，返回 `{status:'PASSED'}`；否则返回 `{status, subCode, attemptsUsed, attemptsMax}`。 |

`completeLogin` 前先把 `KS_FACE_PENDING` 读到局部变量；不在完成登录前调用 `subject.logout()`，避免会话失效丢失状态。

### 2.4 考生端页面

- `login.jsp`：`needFace=true` 时把表单区切换为「人脸核验」面板（说明：需摄像头、光线充足、正对屏幕；按钮「开始人脸核验」）。点击后加载阿里 Web SDK 脚本（地址按阿里「认证发起页面」文档，实现时核对），调 `getMetaInfo()`，POST `/cloud/ks/face/init`，成功后 `location.href = certifyUrl`。脚本加载失败提示「无法访问阿里云人证核验服务，请检查本机外网」。
- `face_return.jsp`：进入后每 2 秒请求 `/cloud/ks/face/result`，最多 60 秒。
  - `PASSED` → 跳 `/cloud/ks/index`。
  - `FAILED`/`EXPIRED` → 显示 SubCode 中文提示和「已用 N/3 次」；未满 3 次显示「重新核验」（回到登录页的人脸面板），满 3 次显示「请联系监考老师人工放行」。
  - 超时仍 `PENDING` → 显示「核验结果确认中」并提供「重新查询」。

### 2.5 管理端（考试管理 step3）

- 工具栏加 `el-switch`「考生人证核验」，读写 `GET/POST /cloud/api/face/setting`。打开时后端调 `cloudConfigured()`，为 false 时返回警告文案，前端 `$message.warning`。
- `CloudExamService.listRecords` 每行补 `faceState`（未核验 / 已通过 / 人工放行 / 失败 N 次），按 `kw_plan_candidate_id` 批量查 `kw_face_verify`。开关关闭时该列隐藏。
- 操作列加「人工放行」（已通过时禁用），`$prompt` 必填原因（≤200 字），POST `/cloud/api/face/{planId}/{planCandidateId}/manual-pass`。该接口受 `CloudSessionInterceptor` 保护，操作账号取 `kw_site_session.account`。
- 由于表格按「考生 × 科目」成行，同一考生多行显示同一状态；放行一次对该考生所有行生效。

### 2.6 重试

`CloudUploadRetryJob` 新增 `retryFaceManualPass()`，与现有 SCHEDULE 分支同频（120 秒），无云端会话时跳过。

---

## 三、错误处理汇总

| 场景 | 考生看到 |
|---|---|
| 云端第三方账号未启用或不全 | 云端未配置人证核验信息 |
| 本机没有有效云考务会话 / 云端不可达 | 本机未连接云考务，无法人证核验，请联系考务人员 |
| 已达 3 次 | 人证核验已达 3 次上限，请联系监考老师人工放行 |
| 阿里发起失败 | 人证核验发起失败：{原因} |
| 阿里 JS 加载失败 | 无法访问阿里云人证核验服务，请检查本机外网 |
| 待核验会话超时 | 登录已失效，请重新登录 |

## 四、不做的事

- 不做阿里 `CallbackUrl` 回调。
- 不保存阿里返回的人脸照片和视频。
- 不做云端管理页查看核验记录（数据已落表，后续需要再加）。
- 不改测评模式（`SYS_MODE=1`）的登录。
