# RefundCheckoutPaymentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Amount** | **int32** | Amount to refund, in minor units. At most the payment&#39;s &#x60;refundable_amount&#x60;. | 
**MerchantRefundRef** | Pointer to **string** | Your own tag for this refund, sent back in the refund webhooks. It may repeat across refunds. | [optional] 
**Reason** | Pointer to **string** | Free-text reason, sent back in the refund webhooks. | [optional] 

## Methods

### NewRefundCheckoutPaymentRequest

`func NewRefundCheckoutPaymentRequest(amount int32, ) *RefundCheckoutPaymentRequest`

NewRefundCheckoutPaymentRequest instantiates a new RefundCheckoutPaymentRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRefundCheckoutPaymentRequestWithDefaults

`func NewRefundCheckoutPaymentRequestWithDefaults() *RefundCheckoutPaymentRequest`

NewRefundCheckoutPaymentRequestWithDefaults instantiates a new RefundCheckoutPaymentRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAmount

`func (o *RefundCheckoutPaymentRequest) GetAmount() int32`

GetAmount returns the Amount field if non-nil, zero value otherwise.

### GetAmountOk

`func (o *RefundCheckoutPaymentRequest) GetAmountOk() (*int32, bool)`

GetAmountOk returns a tuple with the Amount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAmount

`func (o *RefundCheckoutPaymentRequest) SetAmount(v int32)`

SetAmount sets Amount field to given value.


### GetMerchantRefundRef

`func (o *RefundCheckoutPaymentRequest) GetMerchantRefundRef() string`

GetMerchantRefundRef returns the MerchantRefundRef field if non-nil, zero value otherwise.

### GetMerchantRefundRefOk

`func (o *RefundCheckoutPaymentRequest) GetMerchantRefundRefOk() (*string, bool)`

GetMerchantRefundRefOk returns a tuple with the MerchantRefundRef field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMerchantRefundRef

`func (o *RefundCheckoutPaymentRequest) SetMerchantRefundRef(v string)`

SetMerchantRefundRef sets MerchantRefundRef field to given value.

### HasMerchantRefundRef

`func (o *RefundCheckoutPaymentRequest) HasMerchantRefundRef() bool`

HasMerchantRefundRef returns a boolean if a field has been set.

### GetReason

`func (o *RefundCheckoutPaymentRequest) GetReason() string`

GetReason returns the Reason field if non-nil, zero value otherwise.

### GetReasonOk

`func (o *RefundCheckoutPaymentRequest) GetReasonOk() (*string, bool)`

GetReasonOk returns a tuple with the Reason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReason

`func (o *RefundCheckoutPaymentRequest) SetReason(v string)`

SetReason sets Reason field to given value.

### HasReason

`func (o *RefundCheckoutPaymentRequest) HasReason() bool`

HasReason returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


