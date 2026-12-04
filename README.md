# Ex.No: Making Player Collect Ammo and Increase the Bullet Spawn Count
## NAME:KAVIRAJ P
## REG.NO: 212225230135

# 1. Aim

To implement an ammunition collection system in Unreal Engine 5 using Blueprint Visual Scripting, allowing the player to collect ammo from the game environment and increase the available bullet count.

## 2. Software Requirements

- Unreal Engine 5
- Blueprint Visual Scripting
- Third-Person Character Template
- Ammo Pickup 3D Model
- Bullet Projectile Blueprint

## 3. Introduction

In shooting games, ammunition management is an important gameplay feature. Players need to collect ammunition from the game environment to continue firing their weapons.

Unreal Engine 5 provides Blueprint Visual Scripting to implement an interactive ammo collection system without writing complex code.

In this experiment, an ammo pickup object is created and placed in the game world. When the player touches the ammo object, the system detects the collision and increases the player's available bullet count. The collected ammo object disappears from the scene.

The bullet count is also connected to the firing mechanism so that the player cannot fire when the available ammunition reaches zero.

## 4. Procedure

### Step 1: Open the Existing Project

1. Open the previous Third-Person project in Unreal Engine 5.
2. Open the Third Person Character Blueprint.
3. Locate the existing rifle and bullet spawning logic.
4. Check whether the firing mechanism works correctly.

### Step 2: Create an Ammo Variable

1. Open the Character Blueprint.
2. Navigate to the My Blueprint panel.
3. Create a new variable named `AmmoCount`.
4. Set its variable type to Integer.
5. Set the default value to 10.
6. Compile and save the Blueprint.

This variable stores the total number of bullets available to the player.

### Step 3: Create an Ammo Pickup Blueprint

1. Open the Content Drawer.
2. Create a new Blueprint Class.
3. Select Actor as the parent class.
4. Name it `BP_AmmoPickup`.
5. Open the Blueprint.
6. Add a Static Mesh component to represent the ammunition box.
7. Add a Box Collision component.
8. Adjust the collision box to cover the ammo pickup object.
9. Compile and save.

### Step 4: Configure Ammo Collection

1. Open the `BP_AmmoPickup` Event Graph.
2. Select the Box Collision component.
3. Add the `OnComponentBeginOverlap` event.
4. Use the Other Actor pin to identify the overlapping actor.
5. Use Cast To ThirdPersonCharacter to check whether the overlapping actor is the player.
6. Get the player's `AmmoCount` variable.
7. Add an integer value of 20 to the existing ammo count.
8. Use Set AmmoCount to update the player's ammunition.
9. Add Destroy Actor to remove the collected ammo object.
10. Compile and save.

Now, when the player touches the ammo pickup, 20 additional bullets will be added to the player's ammunition.

### Step 5: Place Ammo in the Game World

1. Open the Level Editor.
2. Find `BP_AmmoPickup` in the Content Drawer.
3. Drag and drop the ammo pickup into the game level.
4. Position it in an accessible location.
5. Adjust its size and rotation.
6. Duplicate the ammo pickup to create multiple collection points.
7. Save the level.

### Step 6: Update the Bullet Firing Mechanism

1. Open the Third Person Character Blueprint.
2. Locate the existing Fire input event.
3. Add a Branch node before the bullet spawning logic.
4. Get the `AmmoCount` variable.
5. Compare the ammo count with zero using the Greater Than node.
6. Connect the comparison result to the Branch condition.
7. Connect the True output to the existing bullet spawning logic.
8. After successfully spawning the bullet, subtract 1 from `AmmoCount`.
9. Use Set AmmoCount to update the value.
10. Compile and save.

This ensures that the player can fire only when ammunition is available.

### Step 7: Test the Ammo Collection System

1. Click Play to start the game.
2. Observe the initial ammunition count of 10.
3. Move the player towards the ammo pickup.
4. Touch the ammo pickup object.
5. Verify that the ammo count increases to 30.
6. Fire the weapon and observe the ammunition decreasing.
7. Collect another ammo pickup and verify the count increases again.
8. Continue firing until the ammo count reaches zero.
9. Verify that the player cannot fire without ammunition.

## 5. Blueprint Logic

### Ammo Collection Logic

`OnComponentBeginOverlap → Cast To ThirdPersonCharacter → Get AmmoCount → Add 20 → Set AmmoCount → Destroy Actor`

### Bullet Firing Logic

`Fire Input → Get AmmoCount → Greater Than 0 → Branch → Spawn Bullet → Subtract 1 → Set AmmoCount`

The ammo collection logic increases the player's available ammunition, while the firing logic decreases the ammunition count whenever a bullet is successfully spawned.

## 6. Testing and Execution

The following tests are performed to verify the system:

| Test | Expected Result |
|---|---|
| Start the game | Ammo count is 10 |
| Collect one ammo box | Ammo count becomes 30 |
| Fire one bullet | Ammo count becomes 29 |
| Collect another ammo box | Ammo count becomes 49 |
| Fire until ammo reaches zero | Firing is disabled |
| Try firing with zero ammo | No bullet is spawned |

## 8. Applications

1. First-person shooter games.
2. Third-person action games.
3. Survival games.
4. Weapon and ammunition management systems.
5. Multiplayer shooting games.
6. Game inventory systems.

## OUTPUT
<img width="1919" height="1013" alt="image" src="https://github.com/user-attachments/assets/aa3f059d-0165-464d-948e-ea174bb5c031" />

<img width="3128" height="1376" alt="Gemini_Generated_Image_wo8pgowo8pgowo8p" src="https://github.com/user-attachments/assets/856d3c6f-816c-4902-b57c-220e8d22a552" />

<img width="1134" height="765" alt="image" src="https://github.com/user-attachments/assets/befeb6b9-945c-4aa6-a474-2680dbd41320" />

## 9. Result

Thus, the ammunition collection system was successfully implemented in Unreal Engine 5 using Blueprint Visual Scripting. The player can collect ammo from the game environment, increase the available bullet count, and use the collected ammunition to fire additional bullets.
