Scriptable Objects:

1. Abstract Item : ScriptableObject
    * _abstract void Use()_
    * _abstract void CreateInstance()_
    1. Equipment: Item
        1. Weapon : Equipment
            1. WeaponRanged : Weapon
            2. WeaponMelee : Weapon
        2. Armor : Equipment
            1. ArmorChest : Armor
            2. ArmorLegs : Armor
    3. Consumable : Item
        1. Potion : Consumable
        2. Buff : Consumable

(Serializable)
1. Abstract ItemInstance
    * Item item
    1. EquipmentInstance
        * Level
        * Experience
    2. ConsumableInstance
        * Count