
# GS Medical
## Status
*Planning*
## Overview
GS medical will be a primarily status based system with an aim towards abstracting numbers out of the userspace without altering the underpinning damage systems needed for balance and also while avoiding changing upstream code wherever possible to avoid merge headaches.
## Detailed feature description
### Damage type changes
- Genetic/cellular: Disabled pending theming
- Radiation: Disabled pending theming
- Bloodloss: Disabled, accounted for through mechanical means
- Asphyx: Possibly renamed. "Exhaustion damage" is more fitting for how it will work mechanically. Changing this on the ui side without backend changes is probably the approach here.
### Damage healed through base metabolism + statuses
#### Blood
Blood will be metabolized at a rate of up to 10 units per minute, and created at a rate of of to 10 x (satiation+hydration), so if you are fully hydrated and fully fed you will produce up to 20 blood per minute. You will only consume blood in order to heal damage, and you will only produce blood if you have less than your max. Producing blood consumes hydration and satiation rapidly. 
Standard hydration and satiation depletion rates may be adjusted to compensate for this. Not sure, thats a balance question.

1 unit of blood consumed will be able to heal 2 units of damage. 
At most, 4 units of any single damage type can be healed per minute through blood metabolism.
Healing will be conditional based on treatment statuses.
#### Oxygenation
Oxygenation is an existing mechanic (its why harpies gasp). We will alter how it works for entities with a GS metabolism to account for how much blood is in the blood stream.
#### Treatment Status components
Initially, there will be 7 treatments available for basic medicine.
- Ice
- bandages
- poultices
- leaches/bloodletting
- blankets
- stitches
- sleep
Each will have a corresponding item or items that apply the status component for a set time period.
(can be tiered, balance question, not part of MVP)
#### Actual healing mechanic
Each implemented damage type will be treatable through some combination of treatment statuses. A primary treatment + a secondary treatment. 
Each different damage type may also have a Contraindication: a treatment that, if applied, (or already active) will potentially worsen the condition. 
Healing will occur passively through blood metabolism, conditionally healing damage types based on status components.
- Blunt: 
	- Primary: Ice
	- Secondary: bloodletting
	- Contra: sleep
- Slash: 
	- Primary: Stitches
	- Secondary: Bandages
	- Contra: Bloodletting
- Peirce: 
	- Primary: Bandages
	- Secondary: Poultices
	- Contra: Bloodletting
- Heat: 
	- Primary: Poultices
	- Secondary: Ice, rinsing
	- Contra: Blankets
- Cold: 
	- Primary: Blankets
	- Secondary: Sleep
	- Contra: Ice
- Shock: 
	- Primary: Bandages
	- Secondary: Blankets
	- Contra: Ice
- Caustic: 
	- Primary: Poultices
	- Secondary: Bandages
	- Contra: none yet
- Poison:
	- Primary: Bloodletting
	- Secondary: Poultices
	- Contra: none yet
- Exhaustion:
	- Primary: Sleep
	- Secondary: Blankets
	- Contra: being awake
We will likely implement a single chem for each damage type that requires space whale oil, but can be used in a pinch to heal someone quickly who may otherwise die, or in emergency scenarios where getting certain people back on their feet immediately is extremely important.
## Development and Balance Considerations
### Code Considerations
Shouldn't require engine changes.

I am thinking there will be between 3 and 6 new C# files (not including tests)
1. MetabolizerSystem.GS.cs, which will extend the existing metabolizersystem and handle metabolism logic for entities with GSMetabolism Components
2. GSMetabolismComponent.cs (if it can't just be a prototype, but I think we want a custom component for event hooks and performant loops regardless)
	1. Will contain a list of MedicalStatusComponents
	2. Uhh
3. MedicalStatusComponent.cs (if something that suits the need we have does not already exist)
	1. Will contain an array of the damage types it heals / hurts and quantity. Damage type by static index, calculated during compile from prototypes.
	2. Will contain a static value saying how much blood it consumes.
	3. Will contain an expiration
	4. Will contain a bool of whether or not its destroyed on expiration vs becomes an item again
	5. Will contain a sprite that is overlayed when the component is present. See CreamPiedComponent
	6. Other modifier values, like movement speed, that are applied while the component is active.
4. Yml tests for the new prototypes
5. Cs tests for the new system
Maybe more depending, but I think thats really it considering the intent to make everything very prototypeable.

There will be a couple new yml files, and some other yml changes.
- Our three starting species will need the metabolism component added to them
- we will need one file for defining MedicalStatus prototypes, like "Bandaged"
- actually I think that might be it?
There will be sprites for as many of the statuses as our spriters want to create sprites for.
- we will need a file for the sprite yml definitions of the sprite overlays for the components. Maybe a seperate one for the items that apply the components. NS.
- we will need RSI files for the sprites.
If we want to go the extra mile, we can do localization. But since rn there won't be much ui/ux for this its optional.
### Balance / Gameplay Considerations
I think this system is elegantly simplistic and creates a lot of room for expansion and emergent gameplay. It also lets us step mostly away from Wizdens metabolism logic and do our own balancing with minimal changes to wizden code. I think the micro balance for these initial 7 treatment types will take a little bit of trial and error, but overall it should be engaging, and make getting hurt actually feel like a bad thing. Its going to take multiple minutes after treatment to be at full again. While undergoing treatment players will have negative modifiers to various aspects of play, making space whale chems extremely valuable and coveted medicine, generally only used in emergencies. 
Contraindicators should serve a meaningful role in keeping surgeons on their toes and provide engaging optimization opportunities for the min_max inclined. 
I think medical is going to be semi weak with these specific starting numbers for balance, but this is just the base of the medical system. The bare minimum so medical can heal people. We will absolutely be building on this.
