# CheckoutPaymentMethod

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** |  | 
**CardBrand** | **NullableString** |  | 
**CardLast4** | **NullableString** |  | 
**WalletType** | **NullableString** |  | 

## Methods

### NewCheckoutPaymentMethod

`func NewCheckoutPaymentMethod(type_ string, cardBrand NullableString, cardLast4 NullableString, walletType NullableString, ) *CheckoutPaymentMethod`

NewCheckoutPaymentMethod instantiates a new CheckoutPaymentMethod object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewCheckoutPaymentMethodWithDefaults

`func NewCheckoutPaymentMethodWithDefaults() *CheckoutPaymentMethod`

NewCheckoutPaymentMethodWithDefaults instantiates a new CheckoutPaymentMethod object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetType

`func (o *CheckoutPaymentMethod) GetType() string`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *CheckoutPaymentMethod) GetTypeOk() (*string, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *CheckoutPaymentMethod) SetType(v string)`

SetType sets Type field to given value.


### GetCardBrand

`func (o *CheckoutPaymentMethod) GetCardBrand() string`

GetCardBrand returns the CardBrand field if non-nil, zero value otherwise.

### GetCardBrandOk

`func (o *CheckoutPaymentMethod) GetCardBrandOk() (*string, bool)`

GetCardBrandOk returns a tuple with the CardBrand field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCardBrand

`func (o *CheckoutPaymentMethod) SetCardBrand(v string)`

SetCardBrand sets CardBrand field to given value.


### SetCardBrandNil

`func (o *CheckoutPaymentMethod) SetCardBrandNil(b bool)`

 SetCardBrandNil sets the value for CardBrand to be an explicit nil

### UnsetCardBrand
`func (o *CheckoutPaymentMethod) UnsetCardBrand()`

UnsetCardBrand ensures that no value is present for CardBrand, not even an explicit nil
### GetCardLast4

`func (o *CheckoutPaymentMethod) GetCardLast4() string`

GetCardLast4 returns the CardLast4 field if non-nil, zero value otherwise.

### GetCardLast4Ok

`func (o *CheckoutPaymentMethod) GetCardLast4Ok() (*string, bool)`

GetCardLast4Ok returns a tuple with the CardLast4 field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCardLast4

`func (o *CheckoutPaymentMethod) SetCardLast4(v string)`

SetCardLast4 sets CardLast4 field to given value.


### SetCardLast4Nil

`func (o *CheckoutPaymentMethod) SetCardLast4Nil(b bool)`

 SetCardLast4Nil sets the value for CardLast4 to be an explicit nil

### UnsetCardLast4
`func (o *CheckoutPaymentMethod) UnsetCardLast4()`

UnsetCardLast4 ensures that no value is present for CardLast4, not even an explicit nil
### GetWalletType

`func (o *CheckoutPaymentMethod) GetWalletType() string`

GetWalletType returns the WalletType field if non-nil, zero value otherwise.

### GetWalletTypeOk

`func (o *CheckoutPaymentMethod) GetWalletTypeOk() (*string, bool)`

GetWalletTypeOk returns a tuple with the WalletType field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetWalletType

`func (o *CheckoutPaymentMethod) SetWalletType(v string)`

SetWalletType sets WalletType field to given value.


### SetWalletTypeNil

`func (o *CheckoutPaymentMethod) SetWalletTypeNil(b bool)`

 SetWalletTypeNil sets the value for WalletType to be an explicit nil

### UnsetWalletType
`func (o *CheckoutPaymentMethod) UnsetWalletType()`

UnsetWalletType ensures that no value is present for WalletType, not even an explicit nil

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


