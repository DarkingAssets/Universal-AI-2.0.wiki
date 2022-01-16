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
* Here is a full working example for getting the needed components and calling an API method for example:
```CSharp
 using UnityEngine;

//Import UniversalAI namespace.
using UniversalAI;
public class APIMethodExample : MonoBehaviour
{
    public GameObject MyAIObject = null; 
    UniversalAISystem AISystem;
    UniversalAICommandManager CommandManager;

    //On Start, we get the needed components from our 'MyAIObject' object.
    void Start()
    {
        AISystem = MyAIObject.GetComponent<UniversalAISystem>();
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
* **Command Manager** component is the main API handler of the **Universal AI 2.0**