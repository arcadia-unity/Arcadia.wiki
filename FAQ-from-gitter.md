(Will improve formatting in the future, just jotting stuff down for now)

Answers to basic questions from https://gitter.im/arcadia-unity/Arcadia

### Q: Is it okay to use regular old atom's to store state on the top level of a namespace? When Should I use ArcadiaState?
A: (from selfsame)  I guess [ArcadiaState's] main feature is the association to a single game object. I'll use normal atoms for any global stuff, and ArcadiaState for :hp etc.