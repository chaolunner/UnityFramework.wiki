StateMachineHandler
---

[[https://github.com/chaolunner/UnityFramework/wiki/images/state-machine-handler.png]]

it's a component that can be added to a state machine state. It's the base class every handler on a state derives from

StateMachineHandler has some predefined handlers : <a href="#onstateenterhandler">OnStateEnterHandler</a>, <a href="#onstateexithandler">OnStateExitHandler</a>, <a href="#onstateikhandler">OnStateIKHandler</a>, <a href="#onstatemovehandler">OnStateMoveHandler</a>, <a href="#onstateupdatehandler">OnStateUpdateHandler</a>, <a href="#onstatemachineenterhandler">OnStateMachineEnterHandler</a>, <a href="#onstatemachineexithandler">OnStateMachineExitHandler</a>, <a href="#onstatenormalizedtimehandler">OnStateNormalizedTimeHandler</a>

- <a id="onstateenterhandler">OnStateEnterHandler</a>

  Execute all the actions under the action list on the first Update frame when a statemachine evaluate this state

- <a id="onstateexithandler">OnStateExitHandler</a>

  Execute all the actions under the action list on the last update frame when a statemachine evaluate this state

- <a id="onstateikhandler">OnStateIKHandler</a>

  Execute all the actions under the action list right after MonoBehaviour.OnAnimatorIK

- <a id="onstatemovehandler">OnStateMoveHandler</a>

  Execute all the actions under the action list right after MonoBehaviour.OnAnimatorMove

- <a id="onstateupdatehandler">OnStateUpdateHandler</a>

  Execute all the actions under the action list at each Update frame except for the first and last frame

- <a id="onstatemachineenterhandler">OnStateMachineEnterHandler</a>

  Execute all the actions under the action list on the first Update frame when making a transition to a StateMachine. This is not called when making a transition into a StateMachine sub-state

- <a id="onstatemachineexithandler">OnStateMachineExitHandler</a>

  Execute all the actions under the action list on the last Update frame when making a transition out of a StateMachine. This is not called when making a transition into a StateMachine sub-state

- <a id="onstatenormalizedtimehandler">OnStateNormalizedTimeHandler</a>

  Execute all the actions under the action list at each fixed interval except for the first and last frame

StateMachineAction
---

[[https://github.com/chaolunner/UnityFramework/wiki/images/state-machine-action.png]]

StateMachineAction has some predefined actions : <a href="#setboolparameter">SetBoolParameter</a>, <a href="#setintparameter">SetIntParameter</a>, <a href="#setfloatparameter">SetFloatParameter</a>, <a href="#setlayerweights">SetLayerWeights</a>, <a href="#publishevent">PublishEvent</a>, <a href="#publishstate">PublishState</a>, <a href="#repeat">Repeat</a>, <a href="#logmessage">LogMessage</a>, <a href="#debugbreak">DebugBreak</a>, <a href="#executedelegateaction">ExecuteDelegateAction</a>, <a href="#delegateaction">DelegateAction</a>

- <a id="setboolparameter">SetBoolParameter</a>

  Sets an Animator bool parameter

- <a id="setintparameter">SetIntParameter</a>

  Sets an Animator int parameter, can also give a range, and then randomly fetch a value in this range

- <a id="setfloatparameter">SetFloatParameter</a>

  Sets an Animator float parameter, can also give a range, and then randomly fetch a value in this range

- <a id="setlayerweights">SetLayerWeights</a>

  Sets the weight of the layer at the given list

- <a id="publishevent">PublishEvent</a>

  Publish a event

- <a id="publishstate">PublishState</a>

  Publish a animator current state info event

- <a id="repeat">Repeat</a>

  Replay animation after how many time intervals

- <a id="logmessage">LogMessage</a>

  Logs message to the Unity Console

- <a id="debugbreak">DebugBreak</a>

  Pauses the editor

- <a id="executedelegateaction">ExecuteDelegateAction</a>

  Execute a delegate action

- <a id="delegateaction">DelegateAction</a>

  It's the base class every delegate action on a <a href="#executedelegateaction">ExecuteDelegateAction</a> from

How to create a custom actions
```
// You can see them at drop down context menu when you click state machine handler's Actions `+` button
// Use UniEasy.ContextMenuAttribute can easy to pack state machine actions into groups
[UniEasy.ContextMenu ("Actions/SetBoolParameter")]
public class SetBoolParameter : StateMachineAction
{
    // Search the script to see the details
    ...
}
```
