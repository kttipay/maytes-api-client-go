# CheckoutRefundPayment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**PaymentUuid** | **string** | The payment refunded, as listed by the payments endpoint | 
**Amount** | **int32** |  | 
**Method** | **string** | &#x60;hold_reduction&#x60;: taken out of an authorised additional before its capture, with no refund at Stripe | 
**Status** | **string** | &#x60;processing&#x60; until Stripe confirms, then &#x60;completed&#x60;; &#x60;failed&#x60; when the money could not be returned | 
**FailureReason** | **NullableString** |  | 
**ProviderRefundId** | **NullableString** | The Stripe refund id (&#x60;re_…&#x60;) on your connected account | 

## Methods

### NewCheckoutRefundPayment

`func NewCheckoutRefundPayment(paymentUuid string, amount int32, method string, status string, failureReason NullableString, providerRefundId NullableString, ) *CheckoutRefundPayment`

NewCheckoutRefundPayment instantiates a new CheckoutRefundPayment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCheckoutRefundPaymentWithDefaults

`func NewCheckoutRefundPaymentWithDefaults() *CheckoutRefundPayment`

NewCheckoutRefundPaymentWithDefaults instantiates a new CheckoutRefundPayment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetPaymentUuid

`func (o *CheckoutRefundPayment) GetPaymentUuid() string`

GetPaymentUuid returns the PaymentUuid field if non-nil, zero value otherwise.

### GetPaymentUuidOk

`func (o *CheckoutRefundPayment) GetPaymentUuidOk() (*string, bool)`

GetPaymentUuidOk returns a tuple with the PaymentUuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPaymentUuid

`func (o *CheckoutRefundPayment) SetPaymentUuid(v string)`

SetPaymentUuid sets PaymentUuid field to given value.


### GetAmount

`func (o *CheckoutRefundPayment) GetAmount() int32`

GetAmount returns the Amount field if non-nil, zero value otherwise.

### GetAmountOk

`func (o *CheckoutRefundPayment) GetAmountOk() (*int32, bool)`

GetAmountOk returns a tuple with the Amount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmount

`func (o *CheckoutRefundPayment) SetAmount(v int32)`

SetAmount sets Amount field to given value.


### GetMethod

`func (o *CheckoutRefundPayment) GetMethod() string`

GetMethod returns the Method field if non-nil, zero value otherwise.

### GetMethodOk

`func (o *CheckoutRefundPayment) GetMethodOk() (*string, bool)`

GetMethodOk returns a tuple with the Method field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMethod

`func (o *CheckoutRefundPayment) SetMethod(v string)`

SetMethod sets Method field to given value.


### GetStatus

`func (o *CheckoutRefundPayment) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *CheckoutRefundPayment) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *CheckoutRefundPayment) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetFailureReason

`func (o *CheckoutRefundPayment) GetFailureReason() string`

GetFailureReason returns the FailureReason field if non-nil, zero value otherwise.

### GetFailureReasonOk

`func (o *CheckoutRefundPayment) GetFailureReasonOk() (*string, bool)`

GetFailureReasonOk returns a tuple with the FailureReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFailureReason

`func (o *CheckoutRefundPayment) SetFailureReason(v string)`

SetFailureReason sets FailureReason field to given value.


### SetFailureReasonNil

`func (o *CheckoutRefundPayment) SetFailureReasonNil(b bool)`

 SetFailureReasonNil sets the value for FailureReason to be an explicit nil

### UnsetFailureReason
`func (o *CheckoutRefundPayment) UnsetFailureReason()`

UnsetFailureReason ensures that no value is present for FailureReason, not even an explicit nil
### GetProviderRefundId

`func (o *CheckoutRefundPayment) GetProviderRefundId() string`

GetProviderRefundId returns the ProviderRefundId field if non-nil, zero value otherwise.

### GetProviderRefundIdOk

`func (o *CheckoutRefundPayment) GetProviderRefundIdOk() (*string, bool)`

GetProviderRefundIdOk returns a tuple with the ProviderRefundId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderRefundId

`func (o *CheckoutRefundPayment) SetProviderRefundId(v string)`

SetProviderRefundId sets ProviderRefundId field to given value.


### SetProviderRefundIdNil

`func (o *CheckoutRefundPayment) SetProviderRefundIdNil(b bool)`

 SetProviderRefundIdNil sets the value for ProviderRefundId to be an explicit nil

### UnsetProviderRefundId
`func (o *CheckoutRefundPayment) UnsetProviderRefundId()`

UnsetProviderRefundId ensures that no value is present for ProviderRefundId, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


