# Decorator types
## Text
Type: `twitch_text`

Description: Extra text information provided with the event.

Fields:
| Field | Type | Description |
|--|--|--|
| `text` | string | The extra text |

## Donation Type
Type: `twitch_donation_type`

Description: The type of the donation that has been received.

Fields:
| Field | Type | Description |
|--|--|--|
| `donation_type` | string | Either `gift_sub` or `cheer`* |

*Note: amount of bits or gift subs donated are stored in the donation event's `total` field.

## Emote
Type: `twitch_emote`

Description: An emote embedded in the text.

Fields:
| Field | Type | Description |
|--|--|--|
| `begin` | int | Index of the character in the string where the emote begins |
| `end` | int | Index of the character in the string where the emote ends |
| `id` | int | ID of the emote in the twitch API |

## Cheer
Type: `twitch_cheer`

Description: Cheer information embedded in a message.

Fields:
| Field | Type | Description |
|--|--|--|
| `begin` | int | Index of the character in the string where the cheermote begins |
| `end` | int | Index of the character in the string where the cheermote ends |
| `total` | int | Amount of bits that have been cheered with this cheermote |

## Badge
Type: `twitch_badge`

Description: Badge information embedded in a message.

Fields:
| Field | Type | Description |
|--|--|--|
| `set_id` | int | The set ID of the badge in the twitch API |

# Event/Decorator Matrix
In which event can each decorator appear
| Stream Event | Possible Decorators |
|--|--|
| `donation` | `twitch_donation_type` |
| `follow` | None |
| `message` | `twitch_emote`, `twitch_cheer`, `twitch_badge` |
| `raid` | None |
| `redeem` | None |
| `subscription`* | `twitch_emote`, `twitch_text` |

*New subscriptions cannot carry a message, so these decorators only appear on re-sub messages.
