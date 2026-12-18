# CheckoutPaymentRefund

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**RefundUuid** | **string** | The refund this belongs to, as listed by the refunds endpoint | 
**Amount** | **int32** |  | 
**Method** | **string** | &#x60;hold_reduction&#x60;: taken out of an authorised additional before its capture, with no refund at Stripe | 
**Status** | **string** | &#x60;processing&#x60; until Stripe confirms, then &#x60;completed&#x60;; &#x60;failed&#x60; when the money could not be returned | 
**FailureReason** | **NullableString** |  | 
**ProviderRefundId** | **NullableString** | The Stripe refund id (&#x60;re_…&#x60;) on your connected account | 
**CreatedAt** | **time.Time** |  | 

## Methods

### NewCheckoutPaymentRefund

`func NewCheckoutPaymentRefund(refundUuid string, amount int32, method string, status string, failureReason NullableString, providerRefundId NullableString, createdAt time.Time, ) *CheckoutPaymentRefund`

NewCheckoutPaymentRefund instantiates a new CheckoutPaymentRefund object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCheckoutPaymentRefundWithDefaults

`func NewCheckoutPaymentRefundWithDefaults() *CheckoutPaymentRefund`

NewCheckoutPaymentRefundWithDefaults instantiates a new CheckoutPaymentRefund object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetRefundUuid

`func (o *CheckoutPaymentRefund) GetRefundUuid() string`

GetRefundUuid returns the RefundUuid field if non-nil, zero value otherwise.

### GetRefundUuidOk

`func (o *CheckoutPaymentRefund) GetRefundUuidOk() (*string, bool)`

GetRefundUuidOk returns a tuple with the RefundUuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefundUuid

`func (o *CheckoutPaymentRefund) SetRefundUuid(v string)`

SetRefundUuid sets RefundUuid field to given value.


### GetAmount

`func (o *CheckoutPaymentRefund) GetAmount() int32`

GetAmount returns the Amount field if non-nil, zero value otherwise.

### GetAmountOk

`func (o *CheckoutPaymentRefund) GetAmountOk() (*int32, bool)`

GetAmountOk returns a tuple with the Amount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmount

`func (o *CheckoutPaymentRefund) SetAmount(v int32)`

SetAmount sets Amount field to given value.


### GetMethod

`func (o *CheckoutPaymentRefund) GetMethod() string`

GetMethod returns the Method field if non-nil, zero value otherwise.

### GetMethodOk

`func (o *CheckoutPaymentRefund) GetMethodOk() (*string, bool)`

GetMethodOk returns a tuple with the Method field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMethod

`func (o *CheckoutPaymentRefund) SetMethod(v string)`

SetMethod sets Method field to given value.


### GetStatus

`func (o *CheckoutPaymentRefund) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *CheckoutPaymentRefund) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *CheckoutPaymentRefund) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetFailureReason

`func (o *CheckoutPaymentRefund) GetFailureReason() string`

GetFailureReason returns the FailureReason field if non-nil, zero value otherwise.

### GetFailureReasonOk

`func (o *CheckoutPaymentRefund) GetFailureReasonOk() (*string, bool)`

GetFailureReasonOk returns a tuple with the FailureReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureReason

`func (o *CheckoutPaymentRefund) SetFailureReason(v string)`

SetFailureReason sets FailureReason field to given value.


### SetFailureReasonNil

`func (o *CheckoutPaymentRefund) SetFailureReasonNil(b bool)`

 SetFailureReasonNil sets the value for FailureReason to be an explicit nil

### UnsetFailureReason
`func (o *CheckoutPaymentRefund) UnsetFailureReason()`

UnsetFailureReason ensures that no value is present for FailureReason, not even an explicit nil
### GetProviderRefundId

`func (o *CheckoutPaymentRefund) GetProviderRefundId() string`

GetProviderRefundId returns the ProviderRefundId field if non-nil, zero value otherwise.

### GetProviderRefundIdOk

`func (o *CheckoutPaymentRefund) GetProviderRefundIdOk() (*string, bool)`

GetProviderRefundIdOk returns a tuple with the ProviderRefundId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderRefundId

`func (o *CheckoutPaymentRefund) SetProviderRefundId(v string)`

SetProviderRefundId sets ProviderRefundId field to given value.


### SetProviderRefundIdNil

`func (o *CheckoutPaymentRefund) SetProviderRefundIdNil(b bool)`

 SetProviderRefundIdNil sets the value for ProviderRefundId to be an explicit nil

### UnsetProviderRefundId
`func (o *CheckoutPaymentRefund) UnsetProviderRefundId()`

UnsetProviderRefundId ensures that no value is present for ProviderRefundId, not even an explicit nil
### GetCreatedAt

`func (o *CheckoutPaymentRefund) GetCreatedAt() time.Time`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *CheckoutPaymentRefund) GetCreatedAtOk() (*time.Time, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *CheckoutPaymentRefund) SetCreatedAt(v time.Time)`

SetCreatedAt sets CreatedAt field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


