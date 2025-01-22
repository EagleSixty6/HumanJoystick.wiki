![](https://drive.google.com/uc?export=view&id=1-wjJfBjjxVdm7WuMeTaKDXvWtCOKoBJW)
Welcome to the HumanJoystick wiki!

In this project, I demonstrate a simple yet robust implementation of a human-joystick (leaning) interface for use in VR.
Once one of the primary triggers is pressed, the user can change their body position to move in the desired direction. The interface is adaptable to various user postures, including crouching, sitting, and standing. However, the trigger must be released and pressed again when switching postures dynamically. The system performs best when the user is seated and remains stable even while looking around.
A snap-turn feature is included to facilitate rotation when the user’s chair or posture is static relative to rotation.
Enjoy exploring the interface! Feel free to reach out with any questions or if you are interested in collaborating on future iterations.

https://youtu.be/k7lDIeBFk4A

# Reference

If you use this project in a research context, please make sure to cite it appropriately ([PDF on ResearchGate](https://www.researchgate.net/publication/388272455_A_Technical_Overview_on_Cutting-Edge_Human-Joystick_Locomotion_aka_Leaning_in_VR_Intuitive_Fun_Calibration-Free_and_Open_Source)):

Daniel Zielasko. 2025. A Technical Overview on Cutting-Edge Human-Joystick Locomotion aka Leaning in VR: Intuitive, Fun, Calibration-Free, and Open Source. In Proceedings of IEEE VR Abstracts and Workshops.

<details>
  <summary>bibtex</summary>
  <pre>
@inproceedings{Zielasko2025humanJoystick,
  author = {Zielasko, Daniel},
  title = {A Technical Overview on Cutting-Edge Human-Joystick Locomotion aka Leaning in VR: Intuitive, Fun, Calibration-Free, and Open Source},
  year = {2025},
  publisher = {IEEE},
  address = {New York, NY, USA},
  booktitle = {Proc. of IEEE VR Abstracts and Workshops}
  }</pre>
</details>

# License and Asset Information  

All scripts included in the `assets/_scripts` folder are provided under the MIT license and made freely available to anyone interested.  

The demo included in this project uses some free assets available from the Unity Asset Store. When redistributing the project, ensure that users also obtain the appropriate free license directly from Unity. The following packages are included, and our thanks go to their creators:  

- **[Lowpoly Style Free Rocks and Plants](https://assetstore.unity.com/packages/3d/environments/landscapes/lowpoly-style-free-rocks-and-plants-145133)**  
- **[Simple Low Poly Nature Pack](https://assetstore.unity.com/packages/3d/environments/landscapes/simple-low-poly-nature-pack-157552)**  
- **[Low Poly Fence Pack](https://assetstore.unity.com/packages/3d/props/exterior/low-poly-fence-pack-61661)**  
- **[Free Fireworks - Fire FX - Nova Sound](https://assetstore.unity.com/packages/audio/sound-fx/free-fireworks-fire-fx-nova-sound-39475)**  
- **[Starter Particle Pack](https://assetstore.unity.com/packages/vfx/particles/starter-particle-pack-83179)**  
- **[Treasure Set - Free Chest](https://assetstore.unity.com/packages/3d/props/interior/treasure-set-free-chest-72345)**  

In the original demo, you follow a small dragon character, which is part of a paid asset:  

- **[Cute Animal Pet (Dragon)](https://assetstore.unity.com/packages/3d/characters/animals/cute-animal-pet-dragon-144683)**  

For this project, the dragon has been replaced with a proxy object in the demo. 