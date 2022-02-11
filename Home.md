![](https://cdn.discordapp.com/attachments/573011864812781568/931209416961822820/IMG_0759.jpg)
**Welcome to the Universal-AI-2.0 wiki!**

**Universal AI** is a professional and modular AI solution for everyone. You can check this wiki for deep info about AI with our well-explained **API Codes**.


# General API Codes

## Getting Started
* To access the **Universal AI** scripts and variables, you need to import our custom **namespace** first. To do so, you can put the code line below on top of your script:
```CSharp
 using UniversalAI;
```
* After importing our namespace, you will need to get the **UniversalAICommandManager** script to access our API methods. You can call code on Start Or Awake for best results:
```CSharp
 CommandManager = YourAIObject.GetComponent<UniversalAICommandManager>();
```
* Here is a full working example for getting the needed components and calling an API method for example: (You need to attach this to your AI GameObject to make it work).

```CSharp
using UnityEngine;

//Import UniversalAI namespace.
using UniversalAI;

public class APIMethodExample : MonoBehaviour
{
    UniversalAISystem AISystem;
    UniversalAICommandManager CommandManager;

    //On Start, we get the needed components from our AI.
    void Start()
    {
        AISystem = GetComponent<UniversalAISystem>();
        CommandManager = AISystem.UniversalAICommandManager;
    }
    
    //As an example, it will refill the AI's health when pressing the T key.
    void Update()
    {
        if (Input.GetKeyDown(KeyCode.T))
        {
            CommandManager.RefillAIHealth();
        }
    }
}
```


## Damage AI
* AI Take Damage Method, can be called from anywhere.
```CSharp
 void TakeDamage(float damageamount, AttackerType attackertype, GameObject attacker)
```
* Usage:
```CSharp
// The method that will damage your AI, you can leave attacker null if you can't get the damager object.
 if(YourAIObject.GetComponent<UniversalAI.UniversalAISystem>() != null)
 {
    YourAIObject.GetComponent<UniversalAI.UniversalAISystem>().TakeDamage(YourDamage, UniversalAI.UniversalAIEnums.AttackerType.Player, YourPlayerObject);
 }
```
***

# Command Manager API
* **Command Manager** component is the main API handler of the **Universal AI 2.0**.

# General

### AddIgnoredTarget
* Adds the given GameObject as ignored list for the AI. AI won't detect and will ignore this GameObject.
```CSharp
 void AddIgnoredTarget(GameObject Target)
```
***
### RemoveIgnoredTarget
* Removes the given GameObject from the ignored list of the AI. AI will no longer ignore this GameObject.
```CSharp
 void RemoveIgnoredTarget(GameObject Target)
```
***
### ClearAllIgnoredTargets
* Removes every GameObject from the ignored list of the AI. AI will no longer ignore these GameObjects.
```CSharp
 void ClearAllIgnoredTargets()
```
***
### GetTarget
* Returns The Current Target GameObject Of The AI. Will Return Null If There Is Currently No Target.
```CSharp
 GameObject GetTarget()
```
***
### SetTarget
* Sets the AI's new target.
```CSharp
 void SetTarget(GameObject newTarget)
```
***
### SetDestination
* Sets the new destination for the AI, (if the AI isn't wandering, AI will go to the given destination whenever it wanders).
```CSharp
 void SetDestination(Vector3 newDestination)
```
***
### StopAIBehaviour
* Stops The AI Behaviour, So The User Can Add Their Custom Actions / Code / Behaviour etc.
```CSharp
 void StopAIBehaviour()
```
***
### StartAIBehaviour
* Starts The AI Behaviour Again.
```CSharp
 void StartAIBehaviour()
```
***
### ChangeDetectionType
* Changes the AI's current detection type.
```CSharp
 void ChangeDetectionType(UniversalAIEnums.DetectionType detectionType)
```
***
### ChangeFaction
* Changes the AI's current faction group.
```CSharp
 void ChangeFaction(UniversalAIEnums.Factions factions)
```
***
### GetDetectionType
* Returns the AI's current detection type.
```CSharp
 UniversalAIEnums.DetectionType GetDetectionType()
```
***
### GetFaction
* Returns the AI's current faction.
```CSharp
 UniversalAIEnums.Factions GetFaction()
```
***
### KillAI
* Kills the AI with a delay or instantly.
```CSharp
 void KillAI(float delay = 0f)
```
***
### FreezeAI
* Freezes the AI with a delay or instantly.
```CSharp
 void FreezeAI(float delay = 0f)
```
***
### UnFreezeAI
* UnFreezes the AI with a delay or instantly.
```CSharp
 void UnFreezeAI(float delay = 0f)
```
***
### ReviveAI
* Revives the AI (can't revive ragdoll death AI).
```CSharp
 void ReviveAI()
```
***
### SetAIHealth
* Sets the AI health.
```CSharp
 void SetAIHealth(float newHealth)
```
***
### RefillAIHealth
* Refills the AI health.
```CSharp
 void RefillAIHealth()
```
***
### GetHealth
* Returns the AI health.
```CSharp
 float GetHealth()
```
***
### ChangeAIType
* Sets the AI type.
```CSharp
 void ChangeAIType(UniversalAIEnums.AIType AIType)
```
***
### ChangeAIConfidence
* Sets the AI confidence.
```CSharp
 void ChangeAIConfidence(UniversalAIEnums.AIConfidence AIConfidence)
```
***
### ChangeAIWanderType
* Sets the AI wander type.
```CSharp
 void ChangeAIWanderType(UniversalAIEnums.WanderType wanderType)
```
***
### GetAIType
* Returns the current AI type.
```CSharp
 UniversalAIEnums.AIType GetAIType()
```
***
### GetAIConfidence
* Returns the current AI confidence.
```CSharp
 UniversalAIEnums.AIConfidence GetAIConfidence()
```
***
### GetAIWanderType
* Returns the current AI wander type.
```CSharp
 UniversalAIEnums.WanderType GetAIWanderType()
```
***
### GetTargetDistance
* Returns the current distance between AI and AI's current target, (Returns -1 if the target is null).
```CSharp
 float GetTargetDistance()
```
***
### EnableHealthRegeneration
* Enables the health regeneration for the AI
```CSharp
 void EnableHealthRegeneration()
```
***
### DisableHealthRegeneration
* Disables the health regeneration for the AI
```CSharp
 void DisableHealthRegeneration()
```
***
# Companion API
* To call these methods, you need to say: **CommandManager.CompanionCommands** instead of only **CommandManager**.

### ChangeAttackState
* Changes the companion AI's attack state (Aggressive, Passive)
```CSharp
 void ChangeAttackState(AttackState newAttackState)
```
***
### ChangeCompanionBehaviour
* Changes the companion AI's behaviour (Follow, Stay)
```CSharp
 void ChangeCompanionBehaviour(CompanionBehaviour newBehaviour)
```
***
# Pet API
* To call these methods, you need to say: **CommandManager.PetCommands** instead of only **CommandManager**.

### ChangePetBehaviour
* Changes the pet AI's behaviour (Follow, Stay)
```CSharp
 void ChangePetBehaviour(PetBehaviour newBehaviour)
```
***