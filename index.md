<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{{ page.title | default: "Sai Sushant Koranne | Game & Engine Programmer" }}</title>
  <link rel="stylesheet" href="{{ '/assets/portfolio.css' | relative_url }}">
</head>
<body style="margin: 0; padding: 0;">

<div class="hud-shell">
  <span class="hud-corner tl" aria-hidden="true"></span>
  <span class="hud-corner tr" aria-hidden="true"></span>
  <span class="hud-corner bl" aria-hidden="true"></span>
  <span class="hud-corner br" aria-hidden="true"></span>
  <header class="hud-hero">
    <div class="hud-hero-frame">
      <div class="hud-accent-bar">
        <span class="pill-cyan"></span>
        <span class="pill-amber"></span>
      </div>
      <h1>Sai Sushant Koranne</h1>
      <p class="hud-subtitle">Game &amp; Engine Programmer</p>
      <p class="hud-stack-line">C++ <span>&middot;</span> DirectX 11 <span>&middot;</span> HLSL <span>&middot;</span> C# <span>&middot;</span> Unity <span>&middot;</span> Unreal Engine</p>
      <p class="hud-welcome">Welcome to my game development portfolio! Here you can find a collection of the games and custom engines I've developed, along with information about my skills and experience in game development.</p>
      <nav class="hud-actions" aria-label="Quick Links">
        <a class="hud-btn hud-btn-primary" href="{{ '/Sai%20Sushant%20Koranne-Resume.pdf' | relative_url }}" target="_blank" rel="noopener">Resume (PDF)</a>
        <a class="hud-btn" href="https://github.com/spoiler335/" target="_blank" rel="noopener">GitHub</a>
        <a class="hud-btn" href="https://www.linkedin.com/in/sai-sushant-a107a51a4" target="_blank" rel="noopener">LinkedIn</a>
        <a class="hud-btn hud-btn-amber" href="mailto:sushantsaige@gmail.com">Email Me</a>
      </nav>
    </div>
  </header>
  <section class="hud-section">
    <div class="hud-section-header">
      <h2>About Me</h2>
      <span class="hud-tag">PROFILE // 01</span>
    </div>
    <div class="hud-panel">
      <p class="hud-lead">I'm a Game Programmer in training at <strong>DePaul University</strong>, with <strong>3 years of industry experience</strong> split between game development and software engineering. I specialize in <strong>C#</strong>, <strong>Unity</strong>, <strong>C++</strong>, and <strong>Unreal Engine</strong>, and I've worked across both 2D and 3D projects—from building gameplay systems to refining player interactions. What excites me most is crafting worlds and mechanics that pull players in and keep them engaged, blending technical precision with creative design.</p>
      <p class="hud-note">For further information, you can refer to my <a href="{{ '/Sai%20Sushant%20Koranne-Resume.pdf' | relative_url }}" target="_blank" rel="noopener">Resume (PDF)</a>.</p>
    </div>
  </section>
  <section class="hud-section">
    <div class="hud-section-header">
      <h2>Skills</h2>
      <span class="hud-tag">TECH-TREE // 02</span>
    </div>
    <div class="hud-skills-grid">
      <div class="skill-node">
        <h3>Programming Languages</h3>
        <div class="chip-group">
          <span class="chip chip-cyan">C</span>
          <span class="chip chip-cyan">C++</span>
          <span class="chip chip-cyan">C#</span>
          <span class="chip">Java</span>
          <span class="chip chip-cyan">HLSL</span>
        </div>
      </div>
      <div class="skill-node">
        <h3>Game Engines</h3>
        <div class="chip-group">
          <span class="chip chip-amber">Unity</span>
          <span class="chip chip-amber">Unreal Engine</span>
          <span class="chip chip-cyan">Custom C++ / C# Engines</span>
        </div>
      </div>
      <div class="skill-node">
        <h3>Graphics &amp; Audio APIs</h3>
        <div class="chip-group">
          <span class="chip chip-cyan">DirectX 11</span>
          <span class="chip chip-cyan">Compute Shaders</span>
          <span class="chip chip-cyan">XAudio2</span>
        </div>
      </div>
      <div class="skill-node">
        <h3>Systems &amp; Tools</h3>
        <div class="chip-group">
          <span class="chip">Data-Oriented ECS</span>
          <span class="chip">Multithreading</span>
          <span class="chip">SIMD Math</span>
          <span class="chip">Protocol Buffers</span>
          <span class="chip">tinygltf</span>
          <span class="chip">Photon PUN2</span>
        </div>
      </div>
      <div class="skill-node">
        <h3>Version Control (VCS)</h3>
        <div class="chip-group">
          <span class="chip">Git</span>
          <span class="chip">Helix P4V (Perforce)</span>
        </div>
      </div>
    </div>
  </section>
  <section class="hud-section">
    <div class="hud-section-header">
      <h2>My Work — Engine &amp; Systems Architecture</h2>
      <span class="hud-tag">CORE SYSTEMS // 03</span>
    </div>
    <article class="project-card card-engine">
      <div class="project-header">
        <div>
          <h3>Game Engine by DirectX 11 Abstraction Using C++ with Data-Oriented ECS</h3>
          <div class="chip-group">
            <span class="chip chip-cyan">C++</span>
            <span class="chip chip-cyan">DirectX 11</span>
            <span class="chip chip-cyan">HLSL Compute Shaders</span>
            <span class="chip">SIMD</span>
            <span class="chip">Protocol Buffers</span>
            <span class="chip">tinygltf</span>
          </div>
        </div>
        <span class="project-badge badge-cyan">Flagship Engine</span>
      </div>
      <ol class="project-list">
        <li><strong>DirectX 11 Rendering Pipeline:</strong> Architected a high-performance custom rendering pipeline in C++ abstracting DirectX 11, providing low-level control over GPU resources, swap chains, structured buffers, and shader pipelines.</li>
        <li><strong>Hybrid OOP-to-ECS Architecture:</strong> Engineered a data-oriented Entity Component System (<code>ECSManager</code>) beneath an existing OOP <code>GameObject</code> facade layer, strictly separating pure POD components (<code>TransformComponent</code>, <code>HierarchyComponent</code>, <code>SkinComponent</code>, <code>AnimMultiComponent</code>) from dedicated update and rendering systems while keeping scene setup ergonomic.</li>
        <li><strong>Cache-Friendly Component Storage &amp; ID Recycling:</strong> Built templated <code>ComponentContainer&lt;T&gt;</code> pools paired with a pre-allocated <code>EntityMan</code> free-list scaling to <code>1,048,576</code> entities, using swap-and-pop compaction with an <code>activeCount</code> cursor to overwrite removed slots in place and eliminate heap churn during runtime scene transitions.</li>
        <li><strong>Extensible Gameplay System Framework:</strong> Designed a modular gameplay architecture combining type erasure (<code>SystemBase</code>), the Template Method pattern (<code>CustomSystem&lt;T&gt;</code>), and compile-time static instance routing to execute <code>OnStart</code>, <code>OnUpdate</code>, and <code>OnDestroy</code> hooks over packed component arrays without runtime type-map overhead.</li>
        <li><strong>Hierarchical Scene Graph &amp; Transformation Systems:</strong> Evolved the engine's Parent-Child-Sibling (PCS) scene graph into a flat, intrusive Left-Child Right-Sibling (LCRS) <code>HierarchyComponent</code>, unifying foundational 3D Translation, Rotation, and Scaling propagation with an iterative reverse-BFS teardown (<code>DestroySubTree</code>) for cycle-safe, leak-free scene unloading.</li>
        <li><strong>GPU Skeletal Animation &amp; Cascaded Multi-Anim Blend Tree:</strong> Implemented compute-shader vertex skinning and an N-clip GPU blend tree (<code>ComputeBlend_MultiAnim</code>) using HLSL compute shaders (<code>MixerA/B/C</code>, <code>WorldComputeC</code>) and extracted hierarchy tables, chaining UAV bone buffers for parallelized bone transformations, simultaneous multi-clip blending, and frame-rate-independent <code>2,000 ms</code> crossfades.</li>
        <li><strong>Custom SIMD Math Library:</strong> Built a SIMD-optimized math library from scratch (Vectors, 4x4 Matrices, Quaternions) supporting real-time 3D transformations, linear algebra operations, and quaternion interpolation.</li>
        <li><strong>GLB Asset Pipeline &amp; Protocol Buffer Serialization:</strong> Integrated <code>tinygltf</code> to parse industry-standard <code>.glb</code> files—extracting raw meshes, texture UVs, joint tables, and skeleton hierarchy tables—and developed a custom converter tool using Google Protocol Buffers to serialize assets into optimized binary messages.</li>
        <li><strong>Efficient Runtime Asset Loading:</strong> Engineered a custom File Library to deserialize binary Protobuf assets directly at runtime, significantly reducing load times compared to standard text-based formats.</li>
      </ol>
      <div class="media-label">Demo Videos</div>
      <div class="media-row two-col">
        <div class="media-frame frame-cyan">
          <iframe src="https://www.youtube.com/embed/2b42L__lZoU" title="Custom DX11 Game Engine Demo 1" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
        </div>
        <div class="media-frame frame-amber">
          <iframe src="https://www.youtube.com/embed/pIatowv1y8M" title="Custom DX11 Game Engine Demo 2" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
        </div>
      </div>
    </article>
    <article class="project-card card-engine">
      <div class="project-header">
        <div>
          <h3>Audio Engine Using C++ in Multithreaded Architecture</h3>
          <div class="chip-group">
            <span class="chip chip-cyan">C++</span>
            <span class="chip chip-cyan">XAudio2</span>
            <span class="chip">Multithreading</span>
            <span class="chip">Asynchronous Streaming</span>
          </div>
        </div>
        <span class="project-badge badge-cyan">Systems Library</span>
      </div>
      <ol class="project-list">
        <li>Developed a C++ multithreaded runtime audio engine library utilizing the <code>XAudio2</code> API for low-level audio processing and playback.</li>
        <li>Designed and implemented multithreaded components including custom handles, an inter-thread queuing system, and thread tracking for efficient audio management.</li>
        <li>Integrated advanced features like asynchronous real-time loading/streaming and a dynamic preemptive priority system for seamless audio experiences.</li>
        <li>Enabled flexible audio control through application-defined user callbacks and data-driven script playback.</li>
        <li>Validated engine robustness through a series of mini-demos, proving the feasibility of the multithreaded audio solution.</li>
      </ol>
      <div class="media-label">Architecture Diagram &amp; Demo Video</div>
      <div class="media-row media-diagram-split">
        <div class="diagram-frame">
          <img src="{{ '/Audio-Arc.png' | relative_url }}" alt="Multithreaded C++ Audio Engine Architecture Diagram" loading="lazy" />
        </div>
        <div class="media-frame frame-cyan">
          <iframe src="https://www.youtube.com/embed/pFoSYXbLc_w" title="Multithreaded C++ Audio Engine Demo" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
        </div>
      </div>
    </article>
    <article class="project-card card-engine">
      <div class="project-header">
        <div>
          <h3>Space Invaders Game (C# — Custom Game Engine)</h3>
          <div class="chip-group">
            <span class="chip chip-cyan">C#</span>
            <span class="chip">Custom Game Engine</span>
            <span class="chip">Design Patterns</span>
            <span class="chip">Object Pooling</span>
          </div>
        </div>
        <span class="project-badge badge-cyan">Engine Architecture</span>
      </div>
      <ol class="project-list">
        <li><strong>Design Pattern-Driven Architecture:</strong> Designed the core architecture of the Space Invaders game using C#, employing various design patterns including <strong>Factory</strong> for dynamic object creation (bullets, enemies), <strong>Observer</strong> for event handling (score updates, game state changes), and <strong>State</strong> for managing different enemy behaviors and game modes.</li>
        <li><strong>Modular &amp; Extensible Gameplay:</strong> Utilized design patterns to ensure modularity and extensibility of game systems, allowing for easy integration of new enemy types, power-ups, or gameplay mechanics without extensive code refactoring.</li>
        <li><strong>Real-Time Performance &amp; Behavior:</strong> Implemented patterns like <strong>Strategy</strong> for different enemy movement and attack behaviors, ensuring flexible, scalable, and optimized real-time execution within the custom C# engine.</li>
        <li><strong>Efficient Object Management:</strong> Applied the <strong>Object Pool</strong> pattern to manage bullet and enemy instances, optimizing performance by reducing runtime object instantiation and destruction overhead.</li>
      </ol>
      <div class="media-label">Demo Video</div>
      <div class="media-row single-centered">
        <div class="media-frame frame-cyan">
          <iframe src="https://www.youtube.com/embed/rV2u6_DlC0s" title="Space Invaders Custom C# Engine Demo" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
        </div>
      </div>
    </article>
  </section>
  <section class="hud-section">
    <div class="hud-section-header header-amber">
      <h2>My Work — Gameplay &amp; AI Projects</h2>
      <span class="hud-tag tag-amber">UNITY &amp; UNREAL // 04</span>
    </div>
    <div class="gameplay-grid">
      <article class="project-card card-gameplay">
        <div class="project-header">
          <div>
            <h3>Multiplayer Top Spin Game (Unity)</h3>
            <div class="chip-group">
              <span class="chip chip-amber">Unity</span>
              <span class="chip">C#</span>
              <span class="chip">Photon PUN2 (RPC)</span>
              <span class="chip">Android</span>
            </div>
          </div>
        </div>
        <ol class="project-list">
          <li>A real-time multiplayer battle game developed for Android.</li>
          <li>Uses the <strong>Photon PUN2</strong> networking API for multiplayer connectivity.</li>
          <li>Synchronizes multiplayer actions and collisions across clients using Remote Procedure Calls (<strong>RPCs</strong>).</li>
          <li>Two players battle each other in the arena using spinning tops.</li>
          <li>When players dash and collide against each other, they lose rotational speed.</li>
          <li>Whenever a player's speed drops to zero, that player loses the match.</li>
        </ol>
        <div class="media-frame frame-amber">
          <iframe src="https://www.youtube.com/embed/XFNV0KTawU4" title="Multiplayer Top Spin Game Demo" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
        </div>
      </article>
      <article class="project-card card-gameplay">
        <div class="project-header">
          <div>
            <h3>Maniacs (Unity)</h3>
            <div class="chip-group">
              <span class="chip chip-amber">Unity</span>
              <span class="chip">C#</span>
              <span class="chip">Horror Survival</span>
            </div>
          </div>
        </div>
        <ol class="project-list">
          <li>A 3D horror survival game built in Unity.</li>
          <li>The player spawns inside a dark, atmospheric location.</li>
          <li>Zombies spawn from randomized locations across the map, chase the player, and attempt to attack.</li>
          <li>The player can collect different types of melee and ranged shooting weapons to fight off and kill the zombies.</li>
        </ol>
        <div class="media-frame frame-amber">
          <iframe src="https://www.youtube.com/embed/YiSdhmQq9RY" title="Maniacs Horror Survival Demo" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
        </div>
      </article>
      <article class="project-card card-gameplay">
        <div class="project-header">
          <div>
            <h3>Little Adventure (Unity)</h3>
            <div class="chip-group">
              <span class="chip chip-amber">Unity</span>
              <span class="chip">C#</span>
              <span class="chip">Trigger &amp; Progression Systems</span>
            </div>
          </div>
        </div>
        <ol class="project-list">
          <li>A compact 3D adventure game built in Unity.</li>
          <li>The level is structured across 3 distinct regions.</li>
          <li>Each region dynamically spawns enemies when the player enters its trigger point.</li>
          <li>Destroying all enemies within a region opens the gateway to the next region.</li>
          <li>Once the player defeats all enemies across all 3 regions, the game is completed.</li>
        </ol>
        <div class="media-frame frame-amber">
          <iframe src="https://www.youtube.com/embed/MS0hBhmG8SY" title="Little Adventure Unity Demo" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
        </div>
      </article>
      <article class="project-card card-gameplay">
        <div class="project-header">
          <div>
            <h3>Bomberman (Unity)</h3>
            <div class="chip-group">
              <span class="chip chip-amber">Unity</span>
              <span class="chip">C#</span>
              <span class="chip">Adaptive Enemy AI</span>
            </div>
          </div>
        </div>
        <ol class="project-list">
          <li>A recreation of the classic Bomberman arcade game in Unity.</li>
          <li>The player navigates a maze-like level while placing bombs to defeat enemies and destroy obstacles.</li>
          <li>The objective is to eliminate all enemies and reach the exit within the time limit.</li>
          <li>At the start of the match, enemies patrol and move randomly through the maze.</li>
          <li>When only 2 enemies remain, their AI switches to evasion—actively moving as far away from the player as possible.</li>
        </ol>
        <div class="media-frame frame-amber">
          <iframe src="https://www.youtube.com/embed/Dw_dUJbwEas" title="Bomberman Unity Demo" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
        </div>
      </article>
      <article class="project-card card-gameplay">
        <div class="project-header">
          <div>
            <h3>Snake Game (Unity)</h3>
            <div class="chip-group">
              <span class="chip chip-amber">Unity</span>
              <span class="chip">C#</span>
              <span class="chip">3D Competitive Arcade</span>
            </div>
          </div>
        </div>
        <ol class="project-list">
          <li>A reimagining of the classic Snake game built in Unity.</li>
          <li>Designed and rendered completely in 3D.</li>
          <li>As the player's snake collects food, its body size continuously grows.</li>
          <li>Includes rival enemy AI snakes competing in the same arena.</li>
          <li>If the player collides with the body of an enemy snake, the player loses.</li>
          <li>If the player attacks the head of an enemy snake, that enemy is eliminated.</li>
        </ol>
        <div class="media-frame frame-amber">
          <iframe src="https://www.youtube.com/embed/xPQqw40An-s" title="3D Snake Game Unity Demo" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
        </div>
      </article>
      <article class="project-card card-gameplay">
        <div class="project-header">
          <div>
            <h3>Obstacles Path (Unreal Engine)</h3>
            <div class="chip-group">
              <span class="chip chip-amber">Unreal Engine</span>
              <span class="chip">Kinematic Obstacles</span>
            </div>
          </div>
        </div>
        <ol class="project-list">
          <li>Multiple dynamic obstacles are placed along the player's pathway.</li>
          <li>Obstacles move vertically, horizontally, rotate, and sweep across the course.</li>
          <li>The player must time their movement to navigate through every hazard and reach the final destination.</li>
        </ol>
        <div class="media-frame frame-amber">
          <iframe src="https://www.youtube.com/embed/wqA9bi4vpoI" title="Obstacles Path Unreal Engine Demo" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
        </div>
      </article>
      <article class="project-card card-gameplay">
        <div class="project-header">
          <div>
            <h3>Warehouse Wreckage (Unreal Engine)</h3>
            <div class="chip-group">
              <span class="chip chip-amber">Unreal Engine</span>
              <span class="chip">Physics &amp; Projectiles</span>
            </div>
          </div>
        </div>
        <ol class="project-list">
          <li>A physics-driven projectile sandbox game built in Unreal Engine.</li>
          <li>Allows the player to dynamically spawn and launch spherical projectiles.</li>
          <li>Impacting stacked cans knocks them down using real-time rigid-body physics.</li>
        </ol>
        <div class="media-frame frame-amber">
          <iframe src="https://www.youtube.com/embed/cjC4mtLGov8" title="Warehouse Wreckage Unreal Engine Demo" loading="lazy" allow="autoplay; fullscreen" allowfullscreen></iframe>
        </div>
      </article>
      <article class="project-card card-gameplay">
        <div class="project-header">
          <div>
            <h3>Racing Game Using Reinforcement Learning (Unity)</h3>
            <div class="chip-group">
              <span class="chip chip-amber">Unity</span>
              <span class="chip">C#</span>
              <span class="chip chip-cyan">Reinforcement Learning</span>
            </div>
          </div>
        </div>
        <ol class="project-list">
          <li>A flight racing game where competing enemy agents are trained using <strong>Reinforcement Learning</strong>.</li>
          <li>A positive reward is given whenever an agent successfully passes through a checkpoint.</li>
          <li>A negative reward penalty is awarded whenever an agent misses a checkpoint, shaping optimal racing lines over training episodes.</li>
        </ol>
        <div class="ai-telemetry-box">
          <div class="telemetry-row"><span>AGENT POLICY</span><strong>RL Flight Navigation</strong></div>
          <div class="telemetry-row"><span>CHECKPOINT PASSED</span><strong class="text-cyan">+ Positive Reward</strong></div>
          <div class="telemetry-row"><span>CHECKPOINT MISSED</span><strong class="text-amber">&minus; Negative Reward</strong></div>
        </div>
      </article>
    </div>
  </section>
  <footer class="hud-footer">
    <div class="hud-section-header">
      <h2>More Works &amp; Contact Me</h2>
      <span class="hud-tag">COMMS // 05</span>
    </div>
    <p class="footer-intro">You can refer to my <a href="https://github.com/spoiler335/" target="_blank" rel="noopener">GitHub</a> profile for more of my work. Feel free to reach out to me if you have any questions or would like to collaborate on a game development project!</p>
    <div class="contact-grid">
      <a class="contact-card" href="https://www.linkedin.com/in/sai-sushant-a107a51a4" target="_blank" rel="noopener">
        <span class="contact-label">LinkedIn</span>
        <span class="contact-val">sai-sushant-a107a51a4</span>
      </a>
      <a class="contact-card" href="mailto:sushantsaige@gmail.com">
        <span class="contact-label">Email</span>
        <span class="contact-val">sushantsaige@gmail.com</span>
      </a>
      <a class="contact-card" href="tel:+13126878202">
        <span class="contact-label">Phone</span>
        <span class="contact-val">+1 (312) 687-8202</span>
      </a>
      <a class="contact-card" href="https://wa.me/+13126878202" target="_blank" rel="noopener">
        <span class="contact-label">WhatsApp</span>
        <span class="contact-val">+1 (312) 687-8202</span>
      </a>
    </div>
  </footer>
</div>
</body>
</html>