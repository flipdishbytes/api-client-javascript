# Flipdish.CreateVoucher

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**VoucherType** | **String** | Voucher Type | [optional] 
**Promotion** | [**CreatePromotion**](CreatePromotion.md) |  | [optional] 
**CreditNoteDetails** | [**CreditNoteDetails**](CreditNoteDetails.md) |  | [optional] 
**LumpDiscountDetails** | [**LumpDiscountDetails**](LumpDiscountDetails.md) |  | [optional] 
**PercentDiscountDetails** | [**PercentDiscountDetails**](PercentDiscountDetails.md) |  | [optional] 
**Code** | **String** | Voucher Code | [optional] 
**Description** | **String** | Voucher Description (Visible on printout) | [optional] 
**Stores** | **[Number]** | Stores that this voucher applies to | [optional] 
**ValidOnOrdersOver** | **Number** | Valid on orders on or above | [optional] 
**TakesPriority** | **Boolean** | Takes priority | [optional] 
**IsEnabled** | **Boolean** | Is voucher enabled | [optional] 
**IsAutomaticallyApplied** | **Boolean** | Is voucher automatically applied | [optional] 
**IncludeDeliveryFee** | **Boolean** | Include delivery fees | [optional] 
**IsValidForDeliveryOrders** | **Boolean** | Valid for delivery orders | [optional] 
**IsValidForPickupOrders** | **Boolean** | Valid for pickup orders | [optional] 
**IsValidForOrdersPayedOnline** | **Boolean** | Valid for orders payed online | [optional] 
**IsValidForOrdersPayedByCash** | **Boolean** | Valid for orders payed in cash | [optional] 
**IsValidForFirstOrderOnly** | **Boolean** | Valid only on the first order by the customer | [optional] 
**IsValidOncePerCustomer** | **Boolean** | Valid once per customer | [optional] 
**IsValidOnlyOnce** | **Boolean** | Valid only once, by any customer (once used cannot be used again by any other customer) | [optional] 
**IsDiscoverable** | **Boolean** | Enables the voucher to be offered in the Voucher Discoverability feature | [optional] 
**IsPromoted** | **Boolean** | Marks the voucher as promoted | [optional] 
**ForceDiscount** | **Boolean** | Force the discount to be applied which bypasses some menu restrictions | [optional] 
**StartDate** | **Date** | Voucher Starts On (Time in UTC) | [optional] 
**ExpiryDate** | **Date** | Voucher Expires On (Time in UTC) | [optional] 
**ChannelRestrictions** | **[String]** | Limit the channels this voucher can be used on | [optional] 
**ValidityPeriods** | [**[ValidityPeriod]**](ValidityPeriod.md) | Periods in which the voucher is valid.  An empty list means the voucher is valid at all times.  When updating the voucher, if this is set to null, the validity periods won&#39;t be updated. | [optional] 
**VoucherSubType** | **String** | Voucher Subtype | [optional] 
**CustomerId** | **Number** | Customer UserID | [optional] 
**MaxRedemptions** | **Number** | Maximum number of times the voucher can be redeemed (used) | [optional] 
**DiscountTags** | **[String]** | RMS Discount tag codes that restrict the voucher. When set, the discount applies only to the order items and modifiers that carry at least one of these tags, and a lump discount amount is taken off each of them, for at most MaxDiscountedLines of them when that is set. Only for PercentageDiscount and LumpDiscount vouchers, and not together with IncludeDeliveryFee. On update: leave out (or send null) to keep the current tags, send an empty list to remove them, which also removes MaxDiscountedLines. Codes are matched ignoring case. | [optional] 
**MaxDiscountedLines** | **Number** | The maximum number of items and modifiers the voucher discounts in one order. Only used when DiscountTags is set: on a voucher without tags it is ignored and not stored, and it is removed when the tags are removed. The cheapest matching ones are discounted first, and ones priced at zero are not counted. If not set then there is no limit. On update: leave out to keep the current value, send null to remove the limit. | [optional] 



## Enum: VoucherTypeEnum


* `PercentageDiscount` (value: `"PercentageDiscount"`)

* `LumpDiscount` (value: `"LumpDiscount"`)

* `AddItem` (value: `"AddItem"`)

* `CreditNote` (value: `"CreditNote"`)

* `FreeDelivery` (value: `"FreeDelivery"`)





## Enum: [ChannelRestrictionsEnum]


* `Ios` (value: `"Ios"`)

* `Android` (value: `"Android"`)

* `Web` (value: `"Web"`)

* `Kiosk` (value: `"Kiosk"`)

* `Pos` (value: `"Pos"`)

* `Google` (value: `"Google"`)





## Enum: VoucherSubTypeEnum


* `None` (value: `"None"`)

* `SignUp` (value: `"SignUp"`)

* `Loyalty` (value: `"Loyalty"`)

* `Loyalty25` (value: `"Loyalty25"`)

* `Retention` (value: `"Retention"`)

* `SecondaryRetention` (value: `"SecondaryRetention"`)

* `Custom` (value: `"Custom"`)




