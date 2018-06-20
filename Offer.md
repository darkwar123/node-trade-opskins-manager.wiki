`Offer` is a class of standart trade offer object

# Standard Trade Offer Object

Parameter | Type | Description
--------- | -----| -------- 
offer    | object | Holds offer and item data
--id    | int | offer id
--sender| object | Offer sender's information
----uid  | int | Sender's uid
----steam_id | string | Senders's SteamID
----display_name | string | Sender's display name
----avatar | string | Sender's avatar image url
--recipient| object | Offer recipient's information
----uid  | int | Recipient's uid
----steam_id | string | Recipient's SteamID
----display_name | string | Recipient's display name
----avatar | string | Recipient's avatar image url
--state | int | Offer state code (See available state constants in [OfferState](https://github.com/darkwar123/node-trade-opskins-manager/blob/master/lib/enums/OfferState.js))
--state_name | string | State's display name
--time_created | int | Offer creation timestamp
--time_updated | int | Last update timestamp
--time_expires | int | Offer expiration timestamp
--message | string | Message from sender to receiver
--sent_by_you | bool | Whether or not offer was sent by you, not outputted on non-authenticated endpoints.
--items_to_receive| array | Items which you will receive if you accept this trade offer. (See [Item](Item))
--items_to_give| array | Items which you will give to your offer partner if you accept this trade offer. (See [Item](Item))