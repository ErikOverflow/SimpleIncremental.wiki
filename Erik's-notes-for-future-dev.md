https://github.com/ErikOverflow/SimpleIncremental/blob/37928c1b8e3d719792afb28abbe99e58d3a6e7de/Simple%20Incremental/Assets/Scripts/Monobehaviours/UIInventorySlot.cs#L13

- Remove the null check and instead call item?.Clicked()
- Change .Clicked() to .Use()