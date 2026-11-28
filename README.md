
Welcome to my game development portfolio! Here you can find a collection of the games I've developed, along with information about my skills and experience in game development.

## About Me

I’m a Game Programmer in training at DePaul University, with 3 years of industry experience split between game development and software engineering. I specialize in C#, Unity, C++, and Unreal Engine, and I’ve worked across both 2D and 3D projects—from building gameplay systems to refining player interactions. What excites me most is crafting worlds and mechanics that pull players in and keep them engaged, blending technical precision with creative design.

For futher information yo can refer my [Resume](./Sai%20Sushant%20Koranne-Resume.pdf).


## My Work

### Game Engine By Dx11 Abstraction using C++ With Data Oriented ECS

1. **DirectX 11 Rendering Pipeline:** Architected a high-performance custom rendering pipeline in C++ abstracting DirectX 11, providing low-level control over GPU resources, swap chains, structured buffers, and shader pipelines.
2. **Hybrid OOP-to-ECS Architecture:** Engineered a data-oriented Entity Component System (ECSManager) beneath an existing OOP GameObject facade layer, strictly separating pure POD components (TransformComponent, HierarchyComponent, SkinComponent, AnimMultiComponent) from dedicated update and rendering systems while keeping scene setup ergonomic.
3. **Cache-Friendly Component Storage & ID Recycling:** Built templated ComponentContainer<T> pools paired with a pre-allocated EntityMan free-list scaling to 1,048,576 entities, using swap-and-pop compaction with an activeCount cursor to overwrite removed slots in place and eliminate heap churn during runtime scene transitions.
4. **Extensible Gameplay System Framework:** Designed a modular gameplay architecture combining type erasure (SystemBase), the Template Method pattern (CustomSystem<T>), and compile-time static instance routing to execute OnStart, OnUpdate, and OnDestroy hooks over packed component arrays without runtime type-map overhead.

5. **Hierarchical Scene Graph & Transformation Systems:** Evolved the engine's Parent-Child-Sibling (PCS) scene graph into a flat, intrusive Left-Child Right-Sibling (LCRS) HierarchyComponent, unifying foundational 3D Translation, Rotation, and Scaling propagation with an iterative reverse-BFS teardown (DestroySubTree) for cycle-safe, leak-free scene unloading.

6. **GPU Skeletal Animation & Cascaded Multi-Anim Blend Tree:** Implemented compute-shader vertex skinning and an $N$-clip GPU blend tree (ComputeBlend_MultiAnim) using HLSL compute shaders (MixerA/B/C, WorldComputeC) and extracted hierarchy tables, chaining UAV bone buffers for parallelized bone transformations, simultaneous multi-clip blending, and frame-rate-independent 2,000 ms crossfades.

7. **Custom SIMD Math Library:** Built a SIMD-optimized math library from scratch (Vectors, 4x4 Matrices, Quaternions) supporting real-time 3D transformations, linear algebra operations, and quaternion interpolation.

8. **GLB Asset Pipeline & Protocol Buffer Serialization:** Integrated tinygltf to parse industry-standard .glb files—extracting raw meshes, texture UVs, joint tables, and skeleton hierarchy tables—and developed a custom converter tool using Google Protocol Buffers to serialize assets into optimized binary messages.

9. **Efficient Runtime Asset Loading:** Engineered a custom File Library to deserialize binary Protobuf assets directly at runtime, significantly reducing load times compared to standard text-based formats

Video:
<div style="display: flex; justify-content: center; gap: 16px; max-width: 1300px; margin: 0 auto;">
  <iframe
    src="https://www.youtube.com/embed/2b42L__lZoU"
    style="flex: 1; aspect-ratio: 4 / 3; border: 1px solid rgba(0, 0, 0, 0.12); border-radius: 12px; overflow: hidden; box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);"
    allow="autoplay"
    allowfullscreen>
  </iframe>
  <iframe
    src="https://www.youtube.com/embed/pIatowv1y8M"
    style="flex: 1; aspect-ratio: 4 / 3; border: 1px solid rgba(0, 0, 0, 0.12); border-radius: 12px; overflow: hidden; box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);"
    allow="autoplay"
    allowfullscreen>
  </iframe>
</div>

### Maniacs(Unity)

Description: 

1. This Game is a Horror Survival Game.
2. The Player is spanned in a dark Location.
3. Zombies spawn from random places and start chasing the player, and try to attack the Player.
4. Player can collect diffent types of melee/shooting weapons to kill the zombies.

Video: 
<iframe src="https://www.youtube.com/embed/YiSdhmQq9RY" width="640" height="480" allow="autoplay" style="border: 1px solid rgba(0, 0, 0, 0.12); border-radius: 12px; overflow: hidden; box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);"></iframe>

### Little-Adventure(Unity)

Description: 

1. This Game is a Small Adventure Game.
2. The Game has 3 Regions.
3. Each Regions Spwans Enemies when a player entered a trigger point.
4. When the player destroyes the Enemies in that regions the gateway to the next region opens.
5. When the player destroyes the enimes in all regions the game is completed.  

Video: 
<iframe src="https://www.youtube.com/embed/MS0hBhmG8SY" width="640" height="480" allow="autoplay" style="border: 1px solid rgba(0, 0, 0, 0.12); border-radius: 12px; overflow: hidden; box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);"></iframe>

### Multiplayer Top Spin Game(Unity)

Description: 
1. It’s an multiplayer game for android. 
2. API used for multiplayer is PUN2.
3. Here for multiplayer connection RPC is used. 
4. Here to player battle with each other with Tops.
5. When player dash against each other, they lose speed.
6. Whenever a player's speed becomes zero, he loses.

Video: 
<iframe src="https://www.youtube.com/embed/XFNV0KTawU4" width="640" height="480" allow="autoplay" style="border: 1px solid rgba(0, 0, 0, 0.12); border-radius: 12px; overflow: hidden; box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);"></iframe>

### Bomberman(Unity)

Description: 
1. Its a clone of the classic Bomberman Game.
2. The Player must navigate a maze-like level while laying bombs to defeat enemies and destroy obstacles.
3. The goal is to eliminate all the enemies and reach the exit within a time limit.
4. Here, at first the enemies move randomly.
5. When there are only 2 enemies remaining, they move away from the player as far as possible.

Video: 
<iframe src="https://www.youtube.com/embed/Dw_dUJbwEas" width="640" height="480" allow="autoplay" style="border: 1px solid rgba(0, 0, 0, 0.12); border-radius: 12px; overflow: hidden; box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);"></iframe>

### Snake Game(Unity)

Description: 

1. The Classic Snake Game Made in Unity.
2. But here the game made in 3d.
3. As the Snake Collects Food its size keps growning.
4. There are also enemy Snake in the Game.
5. If the player attacks the body of the enemy the player looses.
6. If the the Player attcts the head of the enemy the enemy is dead.

Video: 
<iframe src="https://www.youtube.com/embed/xPQqw40An-s" width="640" height="480" style="border: 1px solid rgba(0, 0, 0, 0.12); border-radius: 12px; overflow: hidden; box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);" allow="autoplay"></iframe>

### Obstacles Path(Unreal)

Description: 
1. Many Obstacles are placed in in the pathway of the Player.
2. There Object can Move Vertically, Horizontally, and also can Rotate and sweep.
3. The player has to go through these obstacles and reach his final destination.

Video: 
<iframe src="https://www.youtube.com/embed/wqA9bi4vpoI" width="640" height="480" allow="autoplay" style="border: 1px solid rgba(0, 0, 0, 0.12); border-radius: 12px; overflow: hidden; box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);"></iframe>

### Warehouse Wreckage(Unreal)

Description: 
1. Its a Simple Projectile based Game.
2. Spawn and Launch Spherical Projectiles.
3. Hit Some Cans using those Projectiles and the Cans Fall Down.

Video:
<iframe src="https://www.youtube.com/embed/cjC4mtLGov8" width="640" height="480" allow="autoplay" style="border: 1px solid rgba(0, 0, 0, 0.12); border-radius: 12px; overflow: hidden; box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);"></iframe>

### Racing Game Using Reinforcement Learning(Unity)

Description: 

1. A flight racing game, where the enemy agents are trained using Reinforcement Learning. 
2. A positive Reward is given whenever the agent passes through the check point.
3. If the agent misses the check point a negative reward is awarded.

### Space Invaders Game(C#- Custom Game Engine)

Descrption:

1. Design Pattern-Driven Architecture: Designed the core architecture of the Space Invaders game using C#, employing various design patterns including Factory for dynamic object creation (bullets, enemies), Observer for event handling (score updates, game state changes), and State for managing different enemy behaviors or game modes.
2. Modular & Extensible Gameplay: Utilized design patterns to ensure modularity and extensibility of game systems, allowing for easy integration of new enemy types, power-ups, or gameplay mechanics without extensive code refactoring.
3. Real-time Performance & Behavior: Implemented design patterns like Strategy for different enemy movement or attack patterns, ensuring flexible and optimized real-time behavior within the custom C# engine. According to Medium, these patterns help build scalable, maintainable, and flexible games.
4. Efficient Object Management: Applied patterns such as Object Pool (implicitly or explicitly) to manage bullet and enemy instances, optimizing performance by reducing object instantiation and destruction overhead.

Video:
<iframe src="https://www.youtube.com/embed/rV2u6_DlC0s" width="640" height="480" allow="autoplay" style="border: 1px solid rgba(0, 0, 0, 0.12); border-radius: 12px; overflow: hidden; box-shadow: 0 8px 24px rgba(0, 0, 0, 0.15);"></iframe>

### Audio Engine Usimg C++ in Multithread Aritechture

1. Developed a C++ multithreaded runtime audio engine library, utilizing the XAudio2 API for low-level audio processing and playback.
2. Designed and implemented multithreaded components, including custom handles, inter-threading queuing system, and thread tracking for efficient audio management.
3. Integrated advanced features like asynchronous real-time loading/streaming and a dynamic preemptive priority system for seamless audio experiences.
4. Enabled flexible audio control through application-defined user callbacks and data-driven script playback.
5. Validated engine robustness through a series of mini-demos, proving the feasibility of the multithreaded audio solution.

Architecture:
<img src="./Audio-Arc.png" alt="Description" width="500" height="500">

Video:
<iframe src="https://www.youtube.com/embed/pFoSYXbLc_w" width="640" height="480" allow="autoplay"></iframe>

## Skills

- Programming Languages: 
C, C++, Java, C#
- Game Engines: Unity, Unreal
- VSC : Git, Helix P4V

## More Works

You can refer my [GitHub](https://github.com/spoiler335/) profile for my futher works.

## Contact Me

- [LinkedIn](https://www.linkedin.com/in/sai-sushant-a107a51a4)
- [Mail](mailto:sushantsaige@gmail.com)
- [Phone](tel:+13126878202)
- [WhatsApp](https://wa.me/+13126878202)


Feel free to reach out to me if you have any questions or would like to collaborate on a game development project!
