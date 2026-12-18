# CheckoutRefund

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Uuid** | **string** | The &#x60;refund_id&#x60; of the refund webhooks | 
**MerchantRefundRef** | **NullableString** |  | 
**Reason** | **NullableString** |  | 
**Status** | **string** | &#x60;processing&#x60; until Stripe confirms, then &#x60;completed&#x60;; &#x60;failed&#x60; when the money could not be returned | 
**Amount** | **int32** | Total across the payments refunded, in minor units | 
**Currency** | **string** |  | 
**InitiatedBy** | [**NullableCheckoutRefundInitiatedBy**](CheckoutRefundInitiatedBy.md) |  | 
**CreatedAt** | **time.Time** |  | 
**CompletedAt** | **NullableTime** |  | 
**Payments** | [**[]CheckoutRefundPayment**](CheckoutRefundPayment.md) | One entry per payment this refund returns money from | 

## Methods

### NewCheckoutRefund

`func NewCheckoutRefund(uuid string, merchantRefundRef NullableString, reason NullableString, status string, amount int32, currency string, initiatedBy NullableCheckoutRefundInitiatedBy, createdAt time.Time, completedAt NullableTime, payments []CheckoutRefundPayment, ) *CheckoutRefund`

NewCheckoutRefund instantiates a new CheckoutRefund object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCheckoutRefundWithDefaults

`func NewCheckoutRefundWithDefaults() *CheckoutRefund`

NewCheckoutRefundWithDefaults instantiates a new CheckoutRefund object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUuid

`func (o *CheckoutRefund) GetUuid() string`

GetUuid returns the Uuid field if non-nil, zero value otherwise.

### GetUuidOk

`func (o *CheckoutRefund) GetUuidOk() (*string, bool)`

GetUuidOk returns a tuple with the Uuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUuid

`func (o *CheckoutRefund) SetUuid(v string)`

SetUuid sets Uuid field to given value.


### GetMerchantRefundRef

`func (o *CheckoutRefund) GetMerchantRefundRef() string`

GetMerchantRefundRef returns the MerchantRefundRef field if non-nil, zero value otherwise.

### GetMerchantRefundRefOk

`func (o *CheckoutRefund) GetMerchantRefundRefOk() (*string, bool)`

GetMerchantRefundRefOk returns a tuple with the MerchantRefundRef field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMerchantRefundRef

`func (o *CheckoutRefund) SetMerchantRefundRef(v string)`

SetMerchantRefundRef sets MerchantRefundRef field to given value.


### SetMerchantRefundRefNil

`func (o *CheckoutRefund) SetMerchantRefundRefNil(b bool)`

 SetMerchantRefundRefNil sets the value for MerchantRefundRef to be an explicit nil

### UnsetMerchantRefundRef
`func (o *CheckoutRefund) UnsetMerchantRefundRef()`

UnsetMerchantRefundRef ensures that no value is present for MerchantRefundRef, not even an explicit nil
### GetReason

`func (o *CheckoutRefund) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *CheckoutRefund) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *CheckoutRefund) SetReason(v string)`

SetReason sets Reason field to given value.


### SetReasonNil

`func (o *CheckoutRefund) SetReasonNil(b bool)`

 SetReasonNil sets the value for Reason to be an explicit nil

### UnsetReason
`func (o *CheckoutRefund) UnsetReason()`

UnsetReason ensures that no value is present for Reason, not even an explicit nil
### GetStatus

`func (o *CheckoutRefund) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *CheckoutRefund) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *CheckoutRefund) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetAmount

`func (o *CheckoutRefund) GetAmount() int32`

GetAmount returns the Amount field if non-nil, zero value otherwise.

### GetAmountOk

`func (o *CheckoutRefund) GetAmountOk() (*int32, bool)`

GetAmountOk returns a tuple with the Amount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmount

`func (o *CheckoutRefund) SetAmount(v int32)`

SetAmount sets Amount field to given value.


### GetCurrency

`func (o *CheckoutRefund) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *CheckoutRefund) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *CheckoutRefund) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetInitiatedBy

`func (o *CheckoutRefund) GetInitiatedBy() CheckoutRefundInitiatedBy`

GetInitiatedBy returns the InitiatedBy field if non-nil, zero value otherwise.

### GetInitiatedByOk

`func (o *CheckoutRefund) GetInitiatedByOk() (*CheckoutRefundInitiatedBy, bool)`

GetInitiatedByOk returns a tuple with the InitiatedBy field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetInitiatedBy

`func (o *CheckoutRefund) SetInitiatedBy(v CheckoutRefundInitiatedBy)`

SetInitiatedBy sets InitiatedBy field to given value.


### SetInitiatedByNil

`func (o *CheckoutRefund) SetInitiatedByNil(b bool)`

 SetInitiatedByNil sets the value for InitiatedBy to be an explicit nil

### UnsetInitiatedBy
`func (o *CheckoutRefund) UnsetInitiatedBy()`

UnsetInitiatedBy ensures that no value is present for InitiatedBy, not even an explicit nil
### GetCreatedAt

`func (o *CheckoutRefund) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CheckoutRefund) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CheckoutRefund) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.


### GetCompletedAt

`func (o *CheckoutRefund) GetCompletedAt() time.Time`

GetCompletedAt returns the CompletedAt field if non-nil, zero value otherwise.

### GetCompletedAtOk

`func (o *CheckoutRefund) GetCompletedAtOk() (*time.Time, bool)`

GetCompletedAtOk returns a tuple with the CompletedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCompletedAt

`func (o *CheckoutRefund) SetCompletedAt(v time.Time)`

SetCompletedAt sets CompletedAt field to given value.


### SetCompletedAtNil

`func (o *CheckoutRefund) SetCompletedAtNil(b bool)`

 SetCompletedAtNil sets the value for CompletedAt to be an explicit nil

### UnsetCompletedAt
`func (o *CheckoutRefund) UnsetCompletedAt()`

UnsetCompletedAt ensures that no value is present for CompletedAt, not even an explicit nil
### GetPayments

`func (o *CheckoutRefund) GetPayments() []CheckoutRefundPayment`

GetPayments returns the Payments field if non-nil, zero value otherwise.

### GetPaymentsOk

`func (o *CheckoutRefund) GetPaymentsOk() (*[]CheckoutRefundPayment, bool)`

GetPaymentsOk returns a tuple with the Payments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayments

`func (o *CheckoutRefund) SetPayments(v []CheckoutRefundPayment)`

SetPayments sets Payments field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


