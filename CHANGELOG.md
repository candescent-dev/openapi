# Changelog

## [1.11.4] - 2026-12-11

### Spec-level breaking changes ⚠️
- Security schemes removed: BearerAuth1

### Removed (6 paths) ⚠️ Breaking
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments`
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/status`
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/status/batch-get`
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/{transactionId}`
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/{transactionId}/cancel`
- `/db-rt-call-status/v1/call-status`

### Schemas removed (33) ⚠️ Breaking
- `CallStatusRequest`
- `CallStatusResponse`
- `PaymentGatewayBatchGetRequest`
- `PaymentGatewayBatchGetResponse`
- `PaymentGatewayCancelRequest`
- `PaymentGatewayCancelResponse`
- `PaymentGatewayCanonicalStatusCode`
- `PaymentGatewayChargeInformation`
- `PaymentGatewayCurrencyAmount`
- `PaymentGatewayGroupHeader`
- `PaymentGatewayHubStatusCode`
- `PaymentGatewayIsoExternalStatus`
- `PaymentGatewayIsoTransactionStatus`
- `PaymentGatewayOriginalTransactionReference`
- `PaymentGatewayParty`
- `PaymentGatewayPartyAccount`
- `PaymentGatewayPaymentDetail`
- `PaymentGatewayPaymentDetailInstructedAmount`
- `PaymentGatewayPaymentDetailReferenceAccount`
- `PaymentGatewayPaymentDetailReferenceAgent`
- … and 13 more

## [1.11.3] - 2026-12-11

- Documentation and metadata updates

## [1.11.2] - 2026-12-03

### Removed (3 paths) ⚠️ Breaking
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/{paymentId}`
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/{paymentId}/cancel`
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/{paymentId}/status`

### Breaking changes (2 paths)
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments`
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/status/batch-get`

### Schemas removed (4) ⚠️ Breaking
- `ErrorResponse1`
- `PaymentGatewayIntermediaryBank`
- `PaymentGatewayMandateInformation`
- `PaymentGatewayPaymentServiceAgent`

### Schemas — breaking changes (8)
- `PaymentGatewayBatchGetRequest`
- `PaymentGatewayCancelResponse`
- `PaymentGatewayParty`
- `PaymentGatewayPartyAccount`
- `PaymentGatewayPaymentDetail`
- `PaymentGatewayPaymentStatusRequest`
- `PaymentGatewayPaymentStatusResponse`
- `PaymentGatewayTransactionInstruction`

### Added (4 paths)
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/status`
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/{transactionId}`
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/{transactionId}/cancel`
- `/db-rt-call-status/v1/call-status`

### Schemas added (15)
- `CallStatusRequest`
- `CallStatusResponse`
- `PaymentGatewayChargeInformation`
- `PaymentGatewayCurrencyAmount`
- `PaymentGatewayOriginalTransactionReference`
- `PaymentGatewayPaymentDetailInstructedAmount`
- `PaymentGatewayPaymentDetailReferenceAccount`
- `PaymentGatewayPaymentDetailReferenceAgent`
- `PaymentGatewayPaymentDetailReferenceParty`
- `PaymentGatewayPaymentDetailReferenceUltimateParty`
- `PaymentGatewayPaymentStatusData`
- `PaymentGatewayPostalAddress`
- `PaymentGatewayServiceError`
- `PaymentGatewayServiceErrorBody`
- `PaymentGatewayStatusReasonInformation`

### Schemas updated (3)
- `PaymentGatewayHubStatusCode`
- `PaymentGatewayPaymentMethod`
- `PaymentGatewayPaymentResponse`

## [1.11.1] - 2026-11-27

### Removed (1 path) ⚠️ Breaking
- `/ux-users/v1/customers/{customerId}/contact-methods`

### Breaking changes (4 paths)
- `/pss/v1/fis/{fiId}/audiences/userListJobs`
- `/pss/v1/fis/{fiId}/audiences/userListJobs/{jobId}`
- `/v1/oauth/token`
- `/v1/userlists`

### Schemas removed (10) ⚠️ Breaking
- `Error4`
- `JobUploadStatus`
- `UploadResponse`
- `UserList`
- `UserListFileDTO`
- `UserListsDTO`
- `UserListsFileResponse`
- `UserListsWithFileMetadata`
- `fileErrorReport`
- `fileStatus`

### Added (6 paths)
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments`
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/status/batch-get`
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/{paymentId}`
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/{paymentId}/cancel`
- `/db-mm-payment-gatewayservice/v1/payment-gatewayservice/payments/{paymentId}/status`
- `/v1/customers/{customerId}/contact-methods`

### Schemas added (32)
- `CreateUserListMetadataRequest`
- `ErrorResponse1`
- `FileErrorReport`
- `FileStatus`
- `PaymentGatewayBatchGetRequest`
- `PaymentGatewayBatchGetResponse`
- `PaymentGatewayCancelRequest`
- `PaymentGatewayCancelResponse`
- `PaymentGatewayCanonicalStatusCode`
- `PaymentGatewayGroupHeader`
- `PaymentGatewayHubStatusCode`
- `PaymentGatewayIntermediaryBank`
- `PaymentGatewayIsoExternalStatus`
- `PaymentGatewayIsoTransactionStatus`
- `PaymentGatewayMandateInformation`
- `PaymentGatewayParty`
- `PaymentGatewayPartyAccount`
- `PaymentGatewayPaymentDetail`
- `PaymentGatewayPaymentMethod`
- `PaymentGatewayPaymentRequest`
- … and 12 more

### Schemas updated (1)
- `FileMetadata`

## [1.10.0] - 2026-08-28

### Removed (1 path) ⚠️ Breaking
- `/v1/customers/{customerId}/contact-methods`

### Breaking changes (9 paths)
- `/pss/v1/fis/{fiId}/audiences/userListJobs`
- `/pss/v1/fis/{fiId}/audiences/userListJobs/{jobId}`
- `/v1/e-statements/preference`
- `/v1/e-statements/{accountId}/disclosures`
- `/v1/reports/e-statements`
- `/v2/e-statements/user/preferences`
- `/v3/jobs`
- `/v3/jobs/{jobId}`
- `/v3/jobs/{jobId}/errors`

### Schemas removed (12) ⚠️ Breaking
- `BasePageDTOListImportJobDTO`
- `BasePageDTOListImportJobErrorDTO`
- `EStatementDisclosure`
- `EStatementDisclosureResponse`
- `EStatementPreferencesRequest`
- `EStatementRequest`
- `HalLink`
- `ImportJobDTO`
- `ImportJobDTOSingle`
- `ImportJobErrorDTO`
- `Links`
- `Pageable`

### Schemas — breaking changes (6)
- `EStatementReport`
- `EStatementReportResponse`
- `Error3`
- `ExperienceGroupsResponse`
- `GroupsWithParticipantsCount`
- `Page1`

### Added (1 path)
- `/ux-users/v1/customers/{customerId}/contact-methods`

### Schemas added (13)
- `AccountType3`
- `EStatementAccountPreference`
- `EStatementAccountPreferencesRequest`
- `EStatementAccountPreferencesResponse`
- `EStatementUserPreferencesRequest`
- `EStatementUserPreferencesResponse`
- `Error4`
- `Job`
- `JobError`
- `JobErrorsResponse`
- `JobsResponse`
- `Link`
- `Link1`

### Schemas updated (1)
- `EStatementReportRequest`

- Documentation updates on 2 paths

## [1.9.0] - 2026-07-27

### Breaking changes (3 paths)
- `/v3/groups`
- `/v3/groups/{groupId}`
- `/v3/groups/{groupId}/participants`

### Schemas removed (6) ⚠️ Breaking
- `BaseGroupsWithParticipantsCountDTO`
- `FileUpload`
- `GroupBaseRequestDTO`
- `GroupBaseResponseDTO`
- `GroupExperienceDTO`
- `UploadResponseDTO`

### Schemas — breaking changes (2)
- `GroupsWithParticipantsCount`
- `Page`

### Schemas added (8)
- `DeleteExperienceGroupResponse`
- `ExperienceGroupRequest`
- `ExperienceGroupResponse`
- `ExperienceGroupsResponse`
- `HalLink`
- `Page1`
- `UploadExperienceGroupParticipantsRequest`
- `UploadExperienceGroupParticipantsResponse`

### Schemas updated (2)
- `BasePageDTOListImportJobDTO`
- `BasePageDTOListImportJobErrorDTO`

- Documentation updates on 1 path

## [1.8.0] - 2026-07-17

### Removed (8 paths) ⚠️ Breaking
- `/v1/fis/{di_fiid}/fiCustomers/{di_ficustomer}/events`
- `/v1/fis/{di_fiid}/fiCustomers/{di_ficustomer}/subscriptions`
- `/v1/fis/{di_fiid}/fiCustomers/{di_ficustomer}/subscriptions/{subscription_id}`
- `/v1/fis/{di_fiid}/subscriptions`
- `/v1/user-status/{userId}`
- `/v2/fis/{di_fiid}/fiCustomers/{di_ficustomer}/accounts`
- `/v2/fis/{fiId}/fiCustomers/{fiCustomerId}`
- `/v4/fis/{di_fiid}/fiCustomers`

### Breaking changes (55 paths)
- `/pss/v1/fis/{fiId}/audiences/userListJobs`
- `/pss/v1/fis/{fiId}/audiences/userListJobs/{jobId}`
- `/v1/accounts`
- `/v1/accounts/{accountId}`
- `/v1/ach-payments`
- `/v1/ach-payments/{paymentId}`
- `/v1/alert-history`
- `/v1/alert-history-content`
- `/v1/alert-preferences`
- `/v1/alert-preferences/{alertPreferenceId}`
- `/v1/alert-templates`
- `/v1/alert-templates/{id}`
- `/v1/alert-types`
- `/v1/alert-types/{id}`
- `/v1/auth-code`
- `/v1/banking-activities`
- `/v1/banking-images`
- `/v1/banking-images/{bankingImageId}`
- `/v1/business-details`
- `/v1/business-entitlements-limits`
- `/v1/business-registration-configs`
- `/v1/business-registrations`
- `/v1/business-registrations/{registrationId}`
- `/v1/client-authorization`
- `/v1/customers/{customerId}`
- `/v1/customers/{customerId}/contact-methods`
- `/v1/customers/{customerId}:accounts`
- `/v1/customers/{customerId}:contact-info`
- `/v1/customers/{customerId}:reset-password`
- `/v1/customers/{customerId}:unlock-user`
- … and 25 more

### Schemas removed (46) ⚠️ Breaking
- `Active`
- `Approved`
- `CurrencyCode3`
- `CurrencyCode4`
- `CurrencyCode5`
- `CurrencyCode6`
- `Error4`
- `Error5`
- `ErrorInfo1`
- `ErrorInfo10`
- `ErrorInfo11`
- `ErrorInfo12`
- `ErrorInfo13`
- `ErrorInfo14`
- `ErrorInfo15`
- `ErrorInfo16`
- `ErrorInfo17`
- `ErrorInfo18`
- `ErrorInfo19`
- `ErrorInfo2`
- … and 26 more

### Schemas — breaking changes (18)
- `AccountStatus1`
- `AccountStatus2`
- `Balance`
- `Balance1`
- `DIAccountType1`
- `Error1`
- `Error2`
- `Error3`
- `Event`
- `Event1`
- `InstitutionCustomer`
- `InstitutionUser`
- `MapItem`
- `Money`
- `RegDLimits`
- `SubUserStatus`
- `UserStatus1`
- `UserStatus2`

### Added (9 paths)
- `/bankingservices/v2/fis/{di_fiid}/fiCustomers/{di_ficustomer}/accounts`
- `/bankingservices/v2/fis/{fiId}/fiCustomers/{fiCustomerId}`
- `/registration/v4/fis/{di_fiid}/fiCustomers`
- `/subscriptions/v1/fis/{di_fiid}/fiCustomers/{di_ficustomer}/events`
- `/subscriptions/v1/fis/{di_fiid}/fiCustomers/{di_ficustomer}/subscriptions`
- `/subscriptions/v1/fis/{di_fiid}/fiCustomers/{di_ficustomer}/subscriptions/{subscription_id}`
- `/subscriptions/v1/fis/{di_fiid}/subscriptions`
- `/v1/user-status/{institutionUserId}`
- `/v2/institution-users/{institutionUserId}`

### Schemas added (9)
- `ContactMethod2`
- `ErrorResponse`
- `IdentificationDocument`
- `InstitutionUserStatus`
- `InstitutionUserSubUser`
- `InstitutionUserV2`
- `PostalAddress1`
- `RequestTraceId`
- `UserStatusAdditionalInfo`

### Schemas updated (27)
- `Account`
- `Account1`
- `AccountTransaction`
- `AccountType`
- `AccountType1`
- `BankingImage`
- `BusinessUser`
- `ChannelInfo`
- `ContactMethod1`
- `DIAccountType`
- `DIAccountType3`
- `DepositAccount`
- `Error`
- `Events`
- `HostPromotion`
- `InvestmentAccount`
- `LoanAccount`
- `Money1`
- `Money2`
- `Money3`
- … and 7 more

- Documentation updates on 5 paths

## [1.7.0] - 2026-07-17

### Spec-level breaking changes ⚠️
- Security schemes removed: BearerAuth

### Removed (4 paths) ⚠️ Breaking
- `/mx/download/{institution_id}/{date}/transactions/created`
- `/mx/users`
- `/mx/{institution_id}/users/{user_id}`
- `/mx/{institution_id}/users/{user_id}/urls/mini_budgets_widget`

### Breaking changes (68 paths)
- `/oauth2/v1/revoke`
- `/oauth2/v1/token`
- `/pss/v1/fis/{fiId}/audiences/userListJobs`
- `/pss/v1/fis/{fiId}/audiences/userListJobs/{jobId}`
- `/v1/accounts`
- `/v1/accounts/{accountId}`
- `/v1/ach-payments`
- `/v1/ach-payments/{paymentId}`
- `/v1/alert-history`
- `/v1/alert-history-content`
- `/v1/alert-preferences`
- `/v1/alert-preferences/{alertPreferenceId}`
- `/v1/alert-templates`
- `/v1/alert-templates/{id}`
- `/v1/alert-types`
- `/v1/alert-types/{id}`
- `/v1/auth-code`
- `/v1/banking-activities`
- `/v1/banking-images`
- `/v1/banking-images/{bankingImageId}`
- `/v1/business-details`
- `/v1/business-entitlements-limits`
- `/v1/business-registration-configs`
- `/v1/business-registrations`
- `/v1/business-registrations/{registrationId}`
- `/v1/client-authorization`
- `/v1/customers/{customerId}`
- `/v1/customers/{customerId}/contact-methods`
- `/v1/customers/{customerId}:accounts`
- `/v1/customers/{customerId}:contact-info`
- … and 38 more

### Schemas removed (13) ⚠️ Breaking
- `AuthCode`
- `ClientAuth`
- `ClientCredentialsRequest`
- `ClientCredentialsResponse`
- `Error6`
- `PasswordRequest`
- `PasswordResponse`
- `RefreshTokenRequest`
- `RefreshTokenResponse`
- `RevokeAccessTokenRequest`
- `Token`
- `User`
- `UsersList`

### Schemas — breaking changes (14)
- `AccountType1`
- `AccountType2`
- `AuthorizationCodeRequest`
- `AuthorizationCodeResponse`
- `CurrencyCode1`
- `CurrencyCode6`
- `Error4`
- `ErrorInfo`
- `ErrorInfo1`
- `ErrorInfo10`
- `ErrorInfo13`
- `ErrorInfo2`
- `ErrorInfo8`
- `Status`

### Added (4 paths)
- `/mx/{institutionId}/{mxRealTimeResourcePath}`
- `/mx/{institutionId}/{mxSsoResourcePath}`
- `/mx/{mxPlatformResourcePath}`
- `/mx/{mxReportingResourcePath}`

### Schemas added (33)
- `AccessTokenRequestV1`
- `AccessTokenRequestV2`
- `AccessTokenResponseV1`
- `AccessTokenResponseV2`
- `AuthorizationCodeGrantRequestV2`
- `AuthorizationCodeGrantResponseV2`
- `AuthorizeClientRequest`
- `AuthorizeClientResponse`
- `ClientCredentialsGrantRequestV1`
- `ClientCredentialsGrantRequestV2`
- `ClientCredentialsGrantResponseV1`
- `ClientCredentialsGrantResponseV2`
- `ErrorInfo19`
- `ErrorInfo20`
- `ErrorInfo21`
- `ErrorInfo22`
- `ErrorInfo23`
- `ErrorInfo24`
- `MxPlatformError`
- `MxRealTimeError`
- … and 13 more

### Schemas updated (16)
- `AccountTransaction`
- `AchTransaction`
- `Balance1`
- `BankingImage`
- `DomesticWireTransaction`
- `ErrorInfo11`
- `InternationalWireTransaction`
- `Money1`
- `Money2`
- `Money3`
- `Money4`
- `Money5`
- `Status1`
- `Status3`
- `Transaction`
- `UXAccount`

## [1.6.1] - 2026-06-12

### Spec-level breaking changes ⚠️
- Base URL / servers changed
- Security schemes removed: BearerAuth

### Removed (63 paths) ⚠️ Breaking
- `/audience/v1/userlists`
- `/auth-code/v1/auth-code`
- `/auth-code/v1/client-authorization`
- `/bankingservices/v2/fis/{di_fiid}/fiCustomers/{di_ficustomer}/accounts`
- `/bankingservices/v2/fis/{fiId}/fiCustomers/{fiCustomerId}`
- `/data-apis/v1/banking-activities`
- `/db-accounts/v1/accounts`
- `/db-accounts/v1/accounts/{accountId}`
- `/db-alerts-delivery/v1/alert-history`
- `/db-alerts-delivery/v1/alert-history-content`
- `/db-alerts-management/v1/alert-templates`
- `/db-alerts-management/v1/alert-templates/{id}`
- `/db-alerts-management/v1/alert-types`
- `/db-alerts-management/v1/alert-types/{id}`
- `/db-alerts-management/v1/institution-alert-types`
- `/db-alerts-management/v1/institution-alert-types/{id}`
- `/db-alerts-preferences/v1/alert-preferences`
- `/db-alerts-preferences/v1/alert-preferences/{alertPreferenceId}`
- `/db-alerts-preferences/v1/institution-alert-preferences`
- `/db-alerts-preferences/v1/institution-alert-preferences/{institutionAlertPreferenceId}`
- … and 43 more

### Breaking changes (9 paths)
- `/mx/download/{institution_id}/{date}/transactions/created`
- `/mx/users`
- `/mx/{institution_id}/users/{user_id}`
- `/mx/{institution_id}/users/{user_id}/urls/mini_budgets_widget`
- `/oauth2/v1/revoke`
- `/oauth2/v1/token`
- `/pss/v1/fis/{fiId}/audiences/userListJobs`
- `/pss/v1/fis/{fiId}/audiences/userListJobs/{jobId}`
- `/v1/oauth/token`

### Schemas removed (25) ⚠️ Breaking
- `Account2`
- `AccountCategory2`
- `AccountCategory3`
- `AccountEvent`
- `AccountStatus3`
- `AccountType3`
- `Account_Nickname`
- `Actions1`
- `DIAccountType4`
- `EStatementPreferencesResponse`
- `Error6`
- `ImageType2`
- `Map`
- `NonSubscriptionEvent`
- `Notification`
- `NotificationEvent`
- `PhoneNumber`
- `PostalAddress1`
- `Term1`
- `TermType2`
- … and 5 more

### Schemas — breaking changes (29)
- `Account`
- `Account1`
- `AccountStatus`
- `AccountStatus1`
- `AccountStatus2`
- `AccountType1`
- `Actions`
- `AuthorizationCodeRequest`
- `AuthorizationCodeResponse`
- `ClientCredentialsRequest`
- `ClientCredentialsResponse`
- `CurrencyCode1`
- `CurrencyCode6`
- `DIAccountType3`
- `Error4`
- `ErrorInfo`
- `ErrorInfo1`
- `ErrorInfo10`
- `ErrorInfo13`
- `ErrorInfo15`
- … and 9 more

### Added (63 paths)
- `/v1/accounts`
- `/v1/accounts/{accountId}`
- `/v1/ach-payments`
- `/v1/ach-payments/{paymentId}`
- `/v1/alert-history`
- `/v1/alert-history-content`
- `/v1/alert-preferences`
- `/v1/alert-preferences/{alertPreferenceId}`
- `/v1/alert-templates`
- `/v1/alert-templates/{id}`
- `/v1/alert-types`
- `/v1/alert-types/{id}`
- `/v1/auth-code`
- `/v1/banking-activities`
- `/v1/banking-images`
- `/v1/banking-images/{bankingImageId}`
- `/v1/business-details`
- `/v1/business-entitlements-limits`
- `/v1/business-registration-configs`
- `/v1/business-registrations`
- … and 43 more

### Schemas added (14)
- `AccessTokenRequest`
- `AccessTokenRequest1`
- `AccessTokenResponse`
- `AccessTokenResponse1`
- `ClientCredentialsGrantRequest`
- `ClientCredentialsGrantResponse`
- `ErrorInfo19`
- `ErrorInfo20`
- `PasswordGrantRequest`
- `PasswordGrantResponse`
- `TokenRequestBase`
- `TokenRequestBase1`
- `TokenResponseBase`
- `TokenResponseBase1`

### Schemas updated (28)
- `AccountTransaction`
- `AccountType`
- `AccountsResponse`
- `AchTransaction`
- `Balance1`
- `BankingImage`
- `CustomerInformation`
- `DIAccountType`
- `DIAccountType1`
- `DIAccountType2`
- `DepositAccount`
- `DomesticWireTransaction`
- `ErrorInfo11`
- `ImageType`
- `InternationalWireTransaction`
- `LoanAccount`
- `Money1`
- `Money2`
- `Money3`
- `Money4`
- … and 8 more

## [1.6.0] - 2026-06-12

### Spec-level breaking changes ⚠️
- Security schemes removed: ClientAuthBasic

### Breaking changes (37 paths)
- `/oauth2/v1/revoke`
- `/oauth2/v1/token`
- `/v1/alert-history`
- `/v1/alert-history-content`
- `/v1/alert-preferences`
- `/v1/alert-preferences/{alertPreferenceId}`
- `/v1/alert-templates`
- `/v1/alert-templates/{id}`
- `/v1/alert-types`
- `/v1/alert-types/{id}`
- `/v1/auth-code`
- `/v1/banking-activities`
- `/v1/business-details`
- `/v1/business-entitlements-limits`
- `/v1/business-registration-configs`
- `/v1/business-registrations`
- `/v1/business-registrations/{registrationId}`
- `/v1/client-authorization`
- `/v1/fis/{di_fiid}/fiCustomers/{di_ficustomer}/events`
- `/v1/fis/{di_fiid}/fiCustomers/{di_ficustomer}/subscriptions`
- `/v1/fis/{di_fiid}/fiCustomers/{di_ficustomer}/subscriptions/{subscription_id}`
- `/v1/fis/{di_fiid}/subscriptions`
- `/v1/institution-alert-preferences`
- `/v1/institution-alert-preferences/{institutionAlertPreferenceId}`
- `/v1/institution-alert-types`
- `/v1/institution-alert-types/{id}`
- `/v1/institution-user-disclosures`
- `/v1/institution-users/{institutionUserId}`
- `/v1/oauth/token`
- `/v1/realtime-events`
- … and 7 more

### Schemas removed (14) ⚠️ Breaking
- `AccessTokenRequest`
- `AccessTokenRequest1`
- `AccessTokenResponse`
- `AccessTokenResponse1`
- `ClientCredentialsGrantRequest`
- `ClientCredentialsGrantResponse`
- `ErrorInfo19`
- `ErrorInfo20`
- `PasswordGrantRequest`
- `PasswordGrantResponse`
- `TokenRequestBase`
- `TokenRequestBase1`
- `TokenResponseBase`
- `TokenResponseBase1`

### Schemas — breaking changes (19)
- `AccountType1`
- `AccountType2`
- `AuthorizationCodeRequest`
- `AuthorizationCodeResponse`
- `ClientCredentialsRequest`
- `ClientCredentialsResponse`
- `CurrencyCode1`
- `CurrencyCode6`
- `Error4`
- `ErrorInfo`
- `ErrorInfo10`
- `ErrorInfo11`
- `ErrorInfo13`
- `ErrorInfo15`
- `ErrorInfo8`
- `PasswordRequest`
- `PasswordResponse`
- `RefreshTokenRequest`
- `RefreshTokenResponse`

### Schemas added (2)
- `Error6`
- `Token`

### Schemas updated (18)
- `AccountTransaction`
- `AchTransaction`
- `Balance1`
- `BankingImage`
- `DomesticWireTransaction`
- `ErrorInfo1`
- `InternationalWireTransaction`
- `Money1`
- `Money2`
- `Money3`
- `Money4`
- `Money5`
- `RevokeAccessTokenRequest`
- `Status`
- `Status1`
- `Status3`
- `Transaction`
- `UXAccount`

## [1.5.0] - 2026-05-21

### Spec-level breaking changes ⚠️
- Security schemes changed: BearerAuth

### Breaking changes (43 paths)
- `/auth-code/v1/auth-code`
- `/auth-code/v1/client-authorization`
- `/bankingservices/v2/fis/{di_fiid}/fiCustomers/{di_ficustomer}/accounts`
- `/data-apis/v1/banking-activities`
- `/db-accounts/v1/accounts`
- `/db-accounts/v1/accounts/{accountId}`
- `/db-alerts-delivery/v1/alert-history`
- `/db-alerts-delivery/v1/alert-history-content`
- `/db-alerts-management/v1/alert-templates`
- `/db-alerts-management/v1/alert-templates/{id}`
- `/db-alerts-management/v1/alert-types`
- `/db-alerts-management/v1/alert-types/{id}`
- `/db-alerts-management/v1/institution-alert-types`
- `/db-alerts-management/v1/institution-alert-types/{id}`
- `/db-alerts-preferences/v1/alert-preferences`
- `/db-alerts-preferences/v1/alert-preferences/{alertPreferenceId}`
- `/db-alerts-preferences/v1/institution-alert-preferences`
- `/db-alerts-preferences/v1/institution-alert-preferences/{institutionAlertPreferenceId}`
- `/db-banking-images/v1/banking-images`
- `/db-banking-images/v1/banking-images/{bankingImageId}`
- `/db-bb-core/v1/business-details`
- `/db-bb-core/v1/business-registration-configs`
- `/db-bb-core/v1/business-registrations`
- `/db-bb-core/v1/business-registrations/{registrationId}`
- `/db-bb-entitlements/v1/business-entitlements-limits`
- `/db-bb-entitlements/v1/user-entitlements-limits`
- `/db-disclosures/v1/institution-disclosures`
- `/db-disclosures/v1/institution-disclosures/{institutionDisclosureId}`
- `/db-disclosures/v1/institution-user-disclosures`
- `/db-events/v1/realtime-events`
- … and 13 more

### Schemas removed (22) ⚠️ Breaking
- `Account3`
- `AccountRefreshStatus`
- `AccountTransaction1`
- `AccountTransactions`
- `Accounts1`
- `Calendar`
- `Controls`
- `CustomerRequest`
- `Filter`
- `HealthStatus`
- `HostTransactionType`
- `InstitutionDisclosures`
- `InstitutionUserDisclosures`
- `Limit`
- `Limits`
- `SearchCriteriaRequestBody`
- `SearchResultResponse`
- `StatementType`
- `TimeZone`
- `TransactionCategory`
- … and 2 more

### Schemas — breaking changes (30)
- `Account`
- `Account1`
- `Account2`
- `AccountId`
- `AccountNumber`
- `AccountStatus1`
- `AccountTransaction`
- `AccountType1`
- `Accounts`
- `Action`
- `AdditionalFilters`
- `Balance1`
- `BankingImage`
- `BankingImages`
- `ContactMethod`
- `CustomerInformation`
- `DisplayFlag`
- `Entitlement`
- `Entitlements`
- `Error5`
- … and 10 more

### Added (4 paths)
- `/db-bb-payments/bbpayments/v1/ach-payments`
- `/db-bb-payments/bbpayments/v1/ach-payments/{paymentId}`
- `/db-bb-payments/bbpayments/v1/wire-payments`
- `/db-bb-payments/bbpayments/v1/wire-payments/{paymentId}`

### Updated (3 paths)
- `/db-users/v1/user-status/{userId}`
- `/mx/{institution_id}/users/{user_id}`
- `/mx/{institution_id}/users/{user_id}/urls/mini_budgets_widget`

### Schemas added (96)
- `AccountCategory1`
- `AccountCategory2`
- `AccountCategory3`
- `AccountStatus2`
- `AccountStatus3`
- `AccountType2`
- `AccountType3`
- `AccountsResponse`
- `AchPayment`
- `AchTransaction`
- `Actions1`
- `Address`
- `AssociatedMembers`
- `BeneficiaryBankDetailsDomestic`
- `BeneficiaryBankDetailsInternational`
- `BeneficiaryDetails`
- `CountryName`
- `CurrencyCode1`
- `CurrencyCode2`
- `CurrencyCode3`
- … and 76 more

### Schemas updated (22)
- `AccountEvent`
- `Balance`
- `BankAccount`
- `BankingActivity`
- `BusinessAddress`
- `BusinessContact`
- `BusinessUser`
- `ContactMethodResponse`
- `Customer`
- `EStatementRequest`
- `ErrorInfo4`
- `ErrorInfo5`
- `Filters`
- `ImageInfoType`
- `ImageView`
- `InstitutionDisclosureDataType`
- `InstitutionUser`
- `RegDLimits`
- `RegDLimits1`
- `Status`
- … and 2 more

- Documentation updates on 22 paths

All notable changes to the Candescent DI OpenAPI specification will be documented in this file.

## [1.3.1] - 2025-04-07

- Initial public release of the Candescent DI OpenAPI specification
