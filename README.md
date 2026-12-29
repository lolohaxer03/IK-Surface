# IK Surface

## An add-on for Blender (4.2) that creates an armature with IK (inverse kinematics) to control the armatures of *JoJo's ASB/R* models, making animation easier.

### *(For now, its interface is in Spanish.)*

Once installed—just like any other add-on—press the "N" key to open the side menu. Look for the "HaxerTools" tab, where you will find "IK Surface."

- The first button, `Crear Surface` (Create Surface), generates an armature with IK (Inverse Kinematics) controls, allowing you to manipulate the model.
- In the first field, select `SURFACE`. 
- In the second field, select the character's armature that you have imported.
- The `Alinear Todo Automaticamente` (Auto-align All) button adjusts the proportions of the "SURFACE" armature to match the selected character armature.
- The `Sincronizar` (Synchronize) button links both armatures, preparing them so you can begin posing your ASBR character.

### **Additional Utilities:**

- The `Detectar sobras` (Detect leftovers) button identifies any bones that aren't linked to anything—essentially, the "leftover" bones.
- Once detected, you can use the `Borrar sobras` (Delete leftovers) button to automatically remove them, ensuring you aren't left with bones that don't control anything.
- The `Reiniciar Modelo` (Reset Model) button unlinks all bones.

## "**Modificaciones**" (Modifications) tab:
The `Arreglar rodillas invertidas` (Fix inverted knees) button is designed for characters like **Kars**—who have slightly unusual anatomy—to prevent their knees from bending in the wrong direction (only use this if that issue actually occurs).

The final section of the tool allows you to **add bones** (it is designed for adding a sequence of bones, though you can also add just one if you wish).

In the first field, enter the name for the new bone(s); for the automatic functionality to work, you must follow the naming convention and numbering of the *original bone*.

*By default, it is set up to create bones for Joseph's scarf.*

`Inicio` (Start) defines the starting number for the **new bone(s)**, which will increment based on the value entered in the `Cantidad` (Quantity) field below.

If you select `Ninguna` (None), a single bone will be created.

Finally, `Padre` (Parent) refers to the original bone to which the new bone(s) will be parented.

<img width="854" height="638" alt="Timeline_1" src="https://github.com/user-attachments/assets/1ed4489c-c7bb-42fa-aec6-57f85e0f3c61" />

### **Characters that don't work:**
- Iggy (and his Stand)
- Pet Shop (and his Stand)
- Harvest
- Horses
- Dinosaurs
- Doppio (has an error in the clavicles)
