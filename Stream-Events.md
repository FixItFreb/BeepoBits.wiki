Stream Events is one of the Event Domains that BeepoBits provides by default. Different streaming website integration addons send their events through this domain for you to capture and interact with. To listen on it, you have to define a listener that subscribes to the `StreamEvents` domain in BeepoBits.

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
      // Your functionality 
    }
  }
}
```
Currently available events types are:
- `donation`
- `follow`
- `message`
- `raid`
- `redeem`
- `subscription`

# Reference
## Donation
The type name of this field is
| Field | Type | Description |
|--|--|--|
| `user_name` | `string` | The name of the user that has donated to your channel |
| `total` | `int` | The total amount that was donated* |
| `decorators` | `Array<Dictionary>` | Check [decorators]() for more info |
*Generally in cents, but website integrations could use this to describe other types of donations with more info provided through decorators.

## Follow
The type name of this field is
| Field | Description |
|--|--|
| `user_name` | The name of the user that has just followed your channel |
| `decorators` | Check [decorators]() for more info |

## `subscription`
| Field | Description |
|--|--|
| `user_name` | The name of the user that has just followed your channel |
| `decorators` | Check [decorators]() for more info |

# Decorators
These are general fields that every integration should be able to provide, but often times most of the details are lost. Decorators are a system for integration plugins to provide extra information that could be used to prettify the resulting event (for example providing emotes with a message.) However since every integration can define their own custom decorators, supporting all of them can be laborious. Consult the wiki pages for integrations relevant for you to see what kind of decorators they provide.

