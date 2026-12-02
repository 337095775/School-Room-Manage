# 任务清单：本地考务考生登录阿里云人证核验

## 云考务

- [x] 1. 数据表与依赖
  - [x] 1.1 新建 `deploy/sql/2026-11-16-face-verify.sql`：`plan_face_verify` 表、索引、CHECK 约束，可重复执行（需求 8.1）；`all.sql` 同步
  - [x] 1.2 根 pom 加 `com.aliyun:cloudauth20190307`（3.14.2），`ruoyi-company` 引入
  - [x] 1.3 实体 `PlanFaceVerify` 与 `PlanFaceVerifyMapper`

- [x] 2. 第三方账号「阿里云人证核验」（需求 1）
  - [x] 2.1 `ThirdPartyConfigSaveRequest` / `ThirdPartyConfigVO` 增加 `aliyunFace`；`ThirdPartySecretKeys` 增加 Secret 键
  - [x] 2.2 `AliyunFaceConfig` record 与 `AliyunFaceConfigService`（`validate`、`runtime`）
  - [x] 2.3 `CompanyEnterpriseDetailService` 保存与回显
  - [x] 2.4 前端 `html/company`：`api/company.ts` 类型，`ThirdPartyView.vue` 新面板与保存校验

- [x] 3. 阿里 SDK 封装 `AliyunFaceClient`（init / describe、主备端点、超时、Client 缓存、日志脱敏）

- [x] 4. 本地对接接口（需求 3、4、5、6、7.6）
  - [x] 4.1 `LocalDataRequests` / `LocalDataVOs` 新增请求与返回 record
  - [x] 4.2 `LocalFaceVerifyService`：config、init（站点校验、锁、已通过、次数、发起）、查询（过期、3 秒节流、结果判定）、manual-pass（幂等）
  - [x] 4.3 `LocalFaceVerifyController`（`/local/v1/face-verify/**`）

## 本地考务

- [x] 5. 数据与参数（需求 2.1）
  - [x] 5.1 `kw_bridge_increment.sql` 追加 `kw_face_verify` 表与 `SYS_KW_FACE_VERIFY` 参数
  - [x] 5.2 实体 `KwFaceVerify` 与 mapper；`CloudProperties` 增加开关读写（刷新缓存）

- [x] 6. `CloudFaceService`：cloudConfigured、localPassed、init、poll、manualPass、retryManualPass（需求 3、4、5、7）

- [x] 7. 考生端登录（需求 3、4、8.3）
  - [x] 7.1 `CloudKsService.login` 拆出 `completeLogin`，开关打开且未通过时写待核验会话状态
  - [x] 7.2 `CloudKsController` 返回 `needFace`；新增 `/cloud/ks/face/init|return|result`
  - [x] 7.3 `KsSessionInterceptor` 白名单 `/cloud/ks/face/`，接口内校验待核验会话
  - [x] 7.4 `login.jsp` 人脸核验面板（加载阿里 Web SDK、getMetaInfo、跳转）
  - [x] 7.5 新建 `face_return.jsp`（轮询、结果与次数展示、SubCode 中文提示）

- [x] 8. 管理端考试管理页（需求 2.2、2.3、7）
  - [x] 8.1 `CloudStepController`：`/cloud/api/face/setting`（GET/POST）、`/cloud/api/face/{planId}/{planCandidateId}/manual-pass`
  - [x] 8.2 `CloudExamService.listRecords` 补 `faceState`
  - [x] 8.3 `step3_exam.jsp`：开关、核验状态列、人工放行按钮与原因输入

- [x] 9. `CloudUploadRetryJob` 增加人工放行补传（需求 7.5）

## 验证

- [ ] 10. 编译与联调（按用户要求本次不编译，由用户自行完成）
  - [ ] 10.1 云考务 `mvn -DskipTests compile`
  - [ ] 10.2 `html/company` 类型检查与构建
  - [ ] 10.3 本地考务项目编译
  - [ ] 10.4 用阿里测试场景走一遍：未配置报错、发起、跳转回跳、通过登录、失败计次、第 4 次被拒、人工放行（含断网补传）、同一计划再次登录免核验
