# Event Domains
Event domains are the main way that BeepoBits uses to distribute events between different addons. A domain registers itself with BeepoCore using an ID, which is then used by different event sources to post events in said domain. Listeners can use the same ID to subscribe to a domain and receive the events.

By default BeepoBits comes some pre-defined event domains:
- `StreamEvents`