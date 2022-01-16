# Table Of Contents
***

## Damage AI
* AI Take Damage Method, can be called from anywhere.
```java
 void TakeDamage(float damageamount, AttackerType attackertype, GameObject attacker)
```
* Usage:
```java
// The method that will damage your AI, you can leave attacker null if you can't get the damager object.
 if(YourAIObject.GetComponent<UniversalAI.UniversalAISystem>() != null)
 {
   YourAIObject.GetComponent<UniversalAI.UniversalAISystem>().TakeDamage(YourDamage, UniversalAI.UniversalAIEnums.AttackerType.Player, YourPlayerObject);
 }
```