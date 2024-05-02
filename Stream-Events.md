Stream Events is one of the Event Domains that BeepoBits provides by default. Different streaming website integration addons send their events through this domain for you to capture and interact with.

Any incoming event will be of the `StreamEvent` type:
```C#
public partial class StreamEvent : BeepoEvent
{
  public StringName type;
  public Dictionary data;
}
```
To listen on it, you have to define a listener that subscribes to the `StreamEvents` domain in BeepoBits:
```C#
public partial class CustomListener : Node, IBeepoListener
{
  public override void _EnterTree()
  {
    BeepoCore.GetInstance().RegisterEventListener("StreamEvents", this);
  }

  public void Notify(BeepoEvent beepoEvent)
  {
    if (beepoEvent is StreamEvent myEvent && myEvent.type = "follow")
    {
      GD.Print("You were just followed by " + myEvent.data["user_name"] + "!");
    }
  }
}
```

Any incoming event will be of the `StreamEvent` type

Currently available events types are:
- `donation`
- `follow`
- `raid`
- `redeem`
- `subscription`

# Reference
## Donation
| Field | Type | Description |
|--|--|--|
| `user_name` | `string` | The name of the user that has donated to your channel |
| `total` | `int` | The total amount that was donated |
| `type` | `string` | What exactly was donated (cents, bits, subscriptions, etc.) Filled by individual implementations.|
| `message` | `string` | A message which the donator provided |
| `is_anonymous` | `bool` | Whether the donation was anonymous. This can mean that the `user_name` field will be empty or null |

## Follow
| Field | Type | Description |
|--|--|--|
| `user_name` | `string` | The name of the user that has just followed your channel |

## Raid
| Field | Type | Description |
|--|--|--|
| `user_name` | `string` | The name of the broadcaster that has raided your channel |
| `viewers` | `int` | The amount of viewers that the raid has brought |

## Redeem
| Field | Type | Description |
|--|--|--|
| `user_name` | `string` | The name of the broadcaster that has redeem a reward in your channel |
| `title` | `string` | The title of the reward that has been redeemed |
| `user_input` | `string` | Any input that the user has provided as part of the redeem |

## Subscription
| Field | Type | Description |
|--|--|--|
| `user_name` | `string` | The name of the user that has just subscribed to your channel |
| `is_gift` | `bool` | Whether the subscription was a gift from another viewer |