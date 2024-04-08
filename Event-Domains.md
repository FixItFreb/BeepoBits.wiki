# Event Domains
Event domains are the main way that BeepoBits uses to distribute events between different addons. A domain registers itself with BeepoCore using an ID, which is then used by different event sources to post events in said domain. Listeners can use the same ID to subscribe to a domain and receive the events.

By default BeepoBits comes some pre-defined event domains:
- [Stream Events](https://github.com/FixItFreb/BeepoBits/wiki/Stream-Events)

## Custom event domains
Should you desire to create your own domain, you can do it by including an `EventDomainNode` node in your scene.
![image](https://github.com/FixItFreb/BeepoBits/assets/155377893/b2a610e4-7c6a-4c83-989b-33f1a2fc2e85)

In the Node's inspector, configure the desired domain ID

![image](https://github.com/FixItFreb/BeepoBits/assets/155377893/9e071367-d671-4b6b-ad94-b0ef8fdeb495)

The event domain should now register itself with BeepoCore whenever the scene is loaded and will be ready to receiver both events and listeners.

## Custom events
The default event class `BeepoEvent` is very barebones and is meant only as a means of transportation for the event system. If you will be using custom events domains, you will most likely want to extend this class to include other information that you require. Below is an example custom event:
```C#
public partial class MyEvent : BeepoEvent
{
  public StringName myType;
  public String myString;
  public int myData;
}
```

## Listeners
In order to receive events from a domain, you will need to define a class that implements the `IBeepoListener` interface:
```C#
public interface IBeepoListener
{
  void Notify(BeepoEvent beepoEvent);
}
```
A class like that can then register itself with an event domain through BeepoCore using the domain's ID and receive events:
```C#
public partial class CustomListener : Node, IBeepoListener
{
  public override void _EnterTree()
  {
    BeepoCore.GetInstance().RegisterEventListener("MyNewID", this);
  }

  public void Notify(BeepoEvent beepoEvent)
  {
    if (beepoEvent is MyEvent myEvent)
    {
      // your implementation
    }
  }
}
```
