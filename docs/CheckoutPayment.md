# CheckoutPayment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Uuid** | **string** | Use this to refund the payment | 
**Type** | **string** | What the payment is. Several payments can share a type; always target a payment by &#x60;uuid&#x60;. | 
**Status** | **string** |  | 
**Amount** | **int32** | What the payer was charged, in minor units | 
**ServiceFeeAmount** | **int32** | The part of &#x60;amount&#x60; that is the Maytes service fee; never refunded | 
**CapturedAmount** | **NullableInt32** | Null while the payment is only authorised | 
**Currency** | **string** |  | 
**CapturedAt** | **NullableTime** |  | 
**RefundedAmount** | **int32** | Completed refunds of this payment | 
**RefundableAmount** | **int32** | The most a refund of this payment may take right now | 
**ReceiptNumber** | **NullableString** | The Maytes receipt number (&#x60;MYT-…&#x60;) the payer can quote, shown in the portal. Null until captured. | 
**ProviderPaymentIntentId** | **NullableString** | The Stripe PaymentIntent id on your connected account | 
**ProviderChargeId** | **NullableString** | The Stripe charge id on your connected account | 
**PaymentMethod** | [**NullableCheckoutPaymentMethod**](CheckoutPaymentMethod.md) |  | 
**Payer** | [**NullableCheckoutPaymentPayer**](CheckoutPaymentPayer.md) | Who paid a &#x60;payment_request&#x60;. Null on the buyer&#39;s own payments. | 
**Refunds** | [**[]CheckoutPaymentRefund**](CheckoutPaymentRefund.md) |  | 

## Methods

### NewCheckoutPayment

`func NewCheckoutPayment(uuid string, type_ string, status string, amount int32, serviceFeeAmount int32, capturedAmount NullableInt32, currency string, capturedAt NullableTime, refundedAmount int32, refundableAmount int32, receiptNumber NullableString, providerPaymentIntentId NullableString, providerChargeId NullableString, paymentMethod NullableCheckoutPaymentMethod, payer NullableCheckoutPaymentPayer, refunds []CheckoutPaymentRefund, ) *CheckoutPayment`

NewCheckoutPayment instantiates a new CheckoutPayment object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCheckoutPaymentWithDefaults

`func NewCheckoutPaymentWithDefaults() *CheckoutPayment`

NewCheckoutPaymentWithDefaults instantiates a new CheckoutPayment object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetUuid

`func (o *CheckoutPayment) GetUuid() string`

GetUuid returns the Uuid field if non-nil, zero value otherwise.

### GetUuidOk

`func (o *CheckoutPayment) GetUuidOk() (*string, bool)`

GetUuidOk returns a tuple with the Uuid field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUuid

`func (o *CheckoutPayment) SetUuid(v string)`

SetUuid sets Uuid field to given value.


### GetType

`func (o *CheckoutPayment) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CheckoutPayment) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CheckoutPayment) SetType(v string)`

SetType sets Type field to given value.


### GetStatus

`func (o *CheckoutPayment) GetStatus() string`

GetStatus returns the Status field if non-nil, zero value otherwise.

### GetStatusOk

`func (o *CheckoutPayment) GetStatusOk() (*string, bool)`

GetStatusOk returns a tuple with the Status field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetStatus

`func (o *CheckoutPayment) SetStatus(v string)`

SetStatus sets Status field to given value.


### GetAmount

`func (o *CheckoutPayment) GetAmount() int32`

GetAmount returns the Amount field if non-nil, zero value otherwise.

### GetAmountOk

`func (o *CheckoutPayment) GetAmountOk() (*int32, bool)`

GetAmountOk returns a tuple with the Amount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmount

`func (o *CheckoutPayment) SetAmount(v int32)`

SetAmount sets Amount field to given value.


### GetServiceFeeAmount

`func (o *CheckoutPayment) GetServiceFeeAmount() int32`

GetServiceFeeAmount returns the ServiceFeeAmount field if non-nil, zero value otherwise.

### GetServiceFeeAmountOk

`func (o *CheckoutPayment) GetServiceFeeAmountOk() (*int32, bool)`

GetServiceFeeAmountOk returns a tuple with the ServiceFeeAmount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetServiceFeeAmount

`func (o *CheckoutPayment) SetServiceFeeAmount(v int32)`

SetServiceFeeAmount sets ServiceFeeAmount field to given value.


### GetCapturedAmount

`func (o *CheckoutPayment) GetCapturedAmount() int32`

GetCapturedAmount returns the CapturedAmount field if non-nil, zero value otherwise.

### GetCapturedAmountOk

`func (o *CheckoutPayment) GetCapturedAmountOk() (*int32, bool)`

GetCapturedAmountOk returns a tuple with the CapturedAmount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapturedAmount

`func (o *CheckoutPayment) SetCapturedAmount(v int32)`

SetCapturedAmount sets CapturedAmount field to given value.


### SetCapturedAmountNil

`func (o *CheckoutPayment) SetCapturedAmountNil(b bool)`

 SetCapturedAmountNil sets the value for CapturedAmount to be an explicit nil

### UnsetCapturedAmount
`func (o *CheckoutPayment) UnsetCapturedAmount()`

UnsetCapturedAmount ensures that no value is present for CapturedAmount, not even an explicit nil
### GetCurrency

`func (o *CheckoutPayment) GetCurrency() string`

GetCurrency returns the Currency field if non-nil, zero value otherwise.

### GetCurrencyOk

`func (o *CheckoutPayment) GetCurrencyOk() (*string, bool)`

GetCurrencyOk returns a tuple with the Currency field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrency

`func (o *CheckoutPayment) SetCurrency(v string)`

SetCurrency sets Currency field to given value.


### GetCapturedAt

`func (o *CheckoutPayment) GetCapturedAt() time.Time`

GetCapturedAt returns the CapturedAt field if non-nil, zero value otherwise.

### GetCapturedAtOk

`func (o *CheckoutPayment) GetCapturedAtOk() (*time.Time, bool)`

GetCapturedAtOk returns a tuple with the CapturedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCapturedAt

`func (o *CheckoutPayment) SetCapturedAt(v time.Time)`

SetCapturedAt sets CapturedAt field to given value.


### SetCapturedAtNil

`func (o *CheckoutPayment) SetCapturedAtNil(b bool)`

 SetCapturedAtNil sets the value for CapturedAt to be an explicit nil

### UnsetCapturedAt
`func (o *CheckoutPayment) UnsetCapturedAt()`

UnsetCapturedAt ensures that no value is present for CapturedAt, not even an explicit nil
### GetRefundedAmount

`func (o *CheckoutPayment) GetRefundedAmount() int32`

GetRefundedAmount returns the RefundedAmount field if non-nil, zero value otherwise.

### GetRefundedAmountOk

`func (o *CheckoutPayment) GetRefundedAmountOk() (*int32, bool)`

GetRefundedAmountOk returns a tuple with the RefundedAmount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefundedAmount

`func (o *CheckoutPayment) SetRefundedAmount(v int32)`

SetRefundedAmount sets RefundedAmount field to given value.


### GetRefundableAmount

`func (o *CheckoutPayment) GetRefundableAmount() int32`

GetRefundableAmount returns the RefundableAmount field if non-nil, zero value otherwise.

### GetRefundableAmountOk

`func (o *CheckoutPayment) GetRefundableAmountOk() (*int32, bool)`

GetRefundableAmountOk returns a tuple with the RefundableAmount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefundableAmount

`func (o *CheckoutPayment) SetRefundableAmount(v int32)`

SetRefundableAmount sets RefundableAmount field to given value.


### GetReceiptNumber

`func (o *CheckoutPayment) GetReceiptNumber() string`

GetReceiptNumber returns the ReceiptNumber field if non-nil, zero value otherwise.

### GetReceiptNumberOk

`func (o *CheckoutPayment) GetReceiptNumberOk() (*string, bool)`

GetReceiptNumberOk returns a tuple with the ReceiptNumber field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReceiptNumber

`func (o *CheckoutPayment) SetReceiptNumber(v string)`

SetReceiptNumber sets ReceiptNumber field to given value.


### SetReceiptNumberNil

`func (o *CheckoutPayment) SetReceiptNumberNil(b bool)`

 SetReceiptNumberNil sets the value for ReceiptNumber to be an explicit nil

### UnsetReceiptNumber
`func (o *CheckoutPayment) UnsetReceiptNumber()`

UnsetReceiptNumber ensures that no value is present for ReceiptNumber, not even an explicit nil
### GetProviderPaymentIntentId

`func (o *CheckoutPayment) GetProviderPaymentIntentId() string`

GetProviderPaymentIntentId returns the ProviderPaymentIntentId field if non-nil, zero value otherwise.

### GetProviderPaymentIntentIdOk

`func (o *CheckoutPayment) GetProviderPaymentIntentIdOk() (*string, bool)`

GetProviderPaymentIntentIdOk returns a tuple with the ProviderPaymentIntentId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderPaymentIntentId

`func (o *CheckoutPayment) SetProviderPaymentIntentId(v string)`

SetProviderPaymentIntentId sets ProviderPaymentIntentId field to given value.


### SetProviderPaymentIntentIdNil

`func (o *CheckoutPayment) SetProviderPaymentIntentIdNil(b bool)`

 SetProviderPaymentIntentIdNil sets the value for ProviderPaymentIntentId to be an explicit nil

### UnsetProviderPaymentIntentId
`func (o *CheckoutPayment) UnsetProviderPaymentIntentId()`

UnsetProviderPaymentIntentId ensures that no value is present for ProviderPaymentIntentId, not even an explicit nil
### GetProviderChargeId

`func (o *CheckoutPayment) GetProviderChargeId() string`

GetProviderChargeId returns the ProviderChargeId field if non-nil, zero value otherwise.

### GetProviderChargeIdOk

`func (o *CheckoutPayment) GetProviderChargeIdOk() (*string, bool)`

GetProviderChargeIdOk returns a tuple with the ProviderChargeId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetProviderChargeId

`func (o *CheckoutPayment) SetProviderChargeId(v string)`

SetProviderChargeId sets ProviderChargeId field to given value.


### SetProviderChargeIdNil

`func (o *CheckoutPayment) SetProviderChargeIdNil(b bool)`

 SetProviderChargeIdNil sets the value for ProviderChargeId to be an explicit nil

### UnsetProviderChargeId
`func (o *CheckoutPayment) UnsetProviderChargeId()`

UnsetProviderChargeId ensures that no value is present for ProviderChargeId, not even an explicit nil
### GetPaymentMethod

`func (o *CheckoutPayment) GetPaymentMethod() CheckoutPaymentMethod`

GetPaymentMethod returns the PaymentMethod field if non-nil, zero value otherwise.

### GetPaymentMethodOk

`func (o *CheckoutPayment) GetPaymentMethodOk() (*CheckoutPaymentMethod, bool)`

GetPaymentMethodOk returns a tuple with the PaymentMethod field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPaymentMethod

`func (o *CheckoutPayment) SetPaymentMethod(v CheckoutPaymentMethod)`

SetPaymentMethod sets PaymentMethod field to given value.


### SetPaymentMethodNil

`func (o *CheckoutPayment) SetPaymentMethodNil(b bool)`

 SetPaymentMethodNil sets the value for PaymentMethod to be an explicit nil

### UnsetPaymentMethod
`func (o *CheckoutPayment) UnsetPaymentMethod()`

UnsetPaymentMethod ensures that no value is present for PaymentMethod, not even an explicit nil
### GetPayer

`func (o *CheckoutPayment) GetPayer() CheckoutPaymentPayer`

GetPayer returns the Payer field if non-nil, zero value otherwise.

### GetPayerOk

`func (o *CheckoutPayment) GetPayerOk() (*CheckoutPaymentPayer, bool)`

GetPayerOk returns a tuple with the Payer field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPayer

`func (o *CheckoutPayment) SetPayer(v CheckoutPaymentPayer)`

SetPayer sets Payer field to given value.


### SetPayerNil

`func (o *CheckoutPayment) SetPayerNil(b bool)`

 SetPayerNil sets the value for Payer to be an explicit nil

### UnsetPayer
`func (o *CheckoutPayment) UnsetPayer()`

UnsetPayer ensures that no value is present for Payer, not even an explicit nil
### GetRefunds

`func (o *CheckoutPayment) GetRefunds() []CheckoutPaymentRefund`

GetRefunds returns the Refunds field if non-nil, zero value otherwise.

### GetRefundsOk

`func (o *CheckoutPayment) GetRefundsOk() (*[]CheckoutPaymentRefund, bool)`

GetRefundsOk returns a tuple with the Refunds field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefunds

`func (o *CheckoutPayment) SetRefunds(v []CheckoutPaymentRefund)`

SetRefunds sets Refunds field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


