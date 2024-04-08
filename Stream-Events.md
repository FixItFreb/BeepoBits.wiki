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
- `message`
- `raid`
- `redeem`
- `subscription`

# Reference
## Donation
| Field | Type | Description |
|--|--|--|
| `user_name` | `string` | The name of the user that has donated to your channel |
| `total` | `int` | The total amount that was donated* |
| `message` | `string` | A message which the donator provided |
| `is_anonymous` | `bool` | Whether the donation was anonymous. This can mean that the `user_name` field will be empty or null |
| `decorators` | `Array<Dictionary>` | Check [decorators](https://github.com/FixItFreb/BeepoBits/wiki/Stream-Events/_edit#decorators) for more info |

*Generally in cents, but website integrations could use this to describe other types of donations with more info provided through decorators.

## Follow
| Field | Type | Description |
|--|--|--|
| `user_name` | `string` | The name of the user that has just followed your channel |
| `decorators` | `Array<Dictionary>` | Check [decorators](https://github.com/FixItFreb/BeepoBits/wiki/Stream-Events/_edit#decorators) for more info |

## Message
| Field | Type | Description |
|--|--|--|
| `user_name` | `string` | The name of the user that has sent a message in your chat |
| `message` | `string` | The message contents that the user sent |
| `decorators` | `Array<Dictionary>` | Check [decorators](https://github.com/FixItFreb/BeepoBits/wiki/Stream-Events/_edit#decorators) for more info |

## Raid
| Field | Type | Description |
|--|--|--|
| `user_name` | `string` | The name of the broadcaster that has raided your channel |
| `viewers` | `int` | The amount of viewers that the raid has brought |
| `decorators` | `Array<Dictionary>` | Check [decorators](https://github.com/FixItFreb/BeepoBits/wiki/Stream-Events/_edit#decorators) for more info |

## Redeem
| Field | Type | Description |
|--|--|--|
| `user_name` | `string` | The name of the broadcaster that has redeem a reward in your channel |
| `title` | `string` | The title of the reward that has been redeemed |
| `user_input` | `string` | Any input that the user has provided as part of the redeem |
| `decorators` | `Array<Dictionary>` | Check [decorators](https://github.com/FixItFreb/BeepoBits/wiki/Stream-Events/_edit#decorators) for more info |

## Subscription
| Field | Type | Description |
|--|--|--|
| `user_name` | `string` | The name of the user that has just subscribed to your channel |
| `is_gift` | `bool` | Whether the subscription was a gift from another viewer |
| `decorators` | `Array<Dictionary>` | Check [decorators](https://github.com/FixItFreb/BeepoBits/wiki/Stream-Events/_edit#decorators) for more info |

# Decorators
These are general fields that every integration should be able to provide, but often times most of the details are lost. Decorators are a system for integration plugins to provide extra information that could be used to prettify the resulting event (for example providing emotes with a message.) However since every integration can define their own custom decorators, supporting all of them can be laborious. Consult the wiki pages for integrations relevant for you to see what kind of decorators they provide.

All decorators should contain a `type` field of type `string` which represents a namespaced identifier for that specific decorator, for example `MyAddonNamespace_MyType`.