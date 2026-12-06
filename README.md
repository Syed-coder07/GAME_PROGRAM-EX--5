## GAME_PROGRAM-EX--5

## Making Player to collect the ammo and increase the bullet spawn count.

NAME: SYED SHAMSHEER ALI B

REG NO: 212225220114

## Aim:

To implement a gameplay feature where the player collects ammo pickups in the game world. Upon collecting ammo, the player's ammo count increases, enabling more bullet spawns (shots).

## Procedure:

1. Setup Player Character
* Open your PlayerCharacter Blueprint.s
* Add a new Integer variable named AmmoCount.
* Set an initial default value (e.g., AmmoCount = 10).
* Ensure you have a shooting mechanism in place that uses AmmoCount to determine if a bullet can be fired.

2. Create Ammo Pickup Blueprint
* Go to the Content Browser → Right-click → Blueprint Class → Select Actor → Name it BP_AmmoPickup.
* Add components: * Static Mesh: Representing the ammo (e.g., a bullet or crate). * Sphere Collision: To detect overlap with the player.
* In the Event Graph of BP_AmmoPickup:
   * Use OnComponentBeginOverlap on the Sphere Collision.
   * Cast to PlayerCharacter.
       * Increase the player’s AmmoCount (e.g., AmmoCount += 5).
       * Optionally, play a pickup sound or effect.
       * Destroy the ammo pickup actor.

3. Update Shooting Logic (Optional)
* In your player’s shooting logic:
* Before spawning a bullet, check if AmmoCount > 0.
   * If true:
   * Spawn bullet.
   * Decrease AmmoCount by 1.

4. Place Ammo in the World
* Drag instances of BP_AmmoPickup into your level from the Content Browser.
* Adjust position, mesh, and pickup range as needed.

OUTPUT:

<img width="1918" height="856" alt="647124062-2309d916-4852-4f56-9c8d-8477f7df0f56" src="https://github.com/user-attachments/assets/c96543e2-8b70-4d7f-973d-be1f1c1a7a76" />

<img width="1335" height="839" alt="647124268-0d04922f-8be8-4736-9763-32aeeb50eb65" src="https://github.com/user-attachments/assets/f87a12d2-a9f5-4573-8234-d7675a9ab7c9" />

<img width="1919" height="1013" alt="647124347-aa3f059d-0165-464d-948e-ea174bb5c031" src="https://github.com/user-attachments/assets/2d961f1d-01ea-4406-98a5-c4f53cd7d254" />

<img width="1134" height="765" alt="647124391-befeb6b9-945c-4aa6-a474-2680dbd41320" src="https://github.com/user-attachments/assets/031fa2ad-3ae8-485c-ba94-21044024357d" />

## RESULT:

* The player starts with a limited number of bullets.
* When the player overlaps with an ammo pickup:
* The ammo is collected.
* The player's AmmoCount increases.
* The player can now fire additional bullets based on the updated ammo count.
