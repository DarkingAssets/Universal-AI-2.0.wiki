![](https://cdn.discordapp.com/attachments/573011864812781568/931209416961822820/IMG_0759.jpg)
**Welcome to the Universal-AI-2.0 wiki!**

**Universal AI** is a professional and modular AI solution for everyone. You can check this wiki for deep info about AI with our well explained **API Codes**.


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