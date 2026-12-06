+++
title = "SkySplat"
description = "Your hub for 3D Gaussian Splatting in Blender and beyond"
+++

<section class="hero-section">
  <!-- INJECT_RELEASE_PILL -->
  <h1>SkySplat: <span class="hero-gradient">3D Gaussian Splatting</span> for Blender</h1>
  <p class="hero-subtitle">Transform drone footage into photorealistic 3D scenes with cutting-edge Gaussian splatting technology</p>
  <div class="hero-buttons">
    <a href="https://github.com/kyjohnso/skysplat_blender" class="btn btn-primary btn-large" target="_blank" rel="noopener noreferrer">
      <svg width="20" height="20" viewBox="0 0 16 16" fill="currentColor" aria-hidden="true">
        <path d="M8 0C3.58 0 0 3.58 0 8c0 3.54 2.29 6.53 5.47 7.59.4.07.55-.17.55-.38 0-.19-.01-.82-.01-1.49-2.01.37-2.53-.49-2.69-.94-.09-.23-.48-.94-.82-1.13-.28-.15-.68-.52-.01-.53.63-.01 1.08.58 1.23.82.72 1.21 1.87.87 2.33.66.07-.52.28-.87.51-1.07-1.78-.2-3.64-.89-3.64-3.95 0-.87.31-1.59.82-2.15-.08-.2-.36-1.02.08-2.12 0 0 .67-.21 2.2.82.64-.18 1.32-.27 2-.27.68 0 1.36.09 2 .27 1.53-1.04 2.2-.82 2.2-.82.44 1.1.16 1.92.08 2.12.51.56.82 1.27.82 2.15 0 3.07-1.87 3.75-3.65 3.95.29.25.54.73.54 1.48 0 1.07-.01 1.93-.01 2.2 0 .21.15.46.55.38A8.013 8.013 0 0016 8c0-4.42-3.58-8-8-8z"/>
      </svg>
      View on GitHub
    </a>
    <a href="/docs/" class="btn btn-secondary btn-large">Get Started</a>
  </div>
  <ul class="hero-facts">
    <li>Free and open source</li>
    <li>Blender 5.0 or newer</li>
    <li>macOS, Windows, Linux</li>
  </ul>
</section>

<figure class="hero-shot">
  <img src="/images/dubrovnik_splat_0.jpg" alt="3D Gaussian Splatting scene of Dubrovnik rendered in the Blender viewport with SkySplat" width="1600" height="841" fetchpriority="high" />
</figure>

<section class="pipeline-strip" aria-label="The SkySplat workflow">
  <ol>
    <li><span>01</span>Video and photos</li>
    <li><span>02</span>Frame extraction</li>
    <li><span>03</span>COLMAP reconstruction</li>
    <li><span>04</span>Align in the viewport</li>
    <li><span>05</span>Brush training</li>
    <li><span>06</span>Gaussian splat in Blender</li>
  </ol>
</section>

<!-- INJECT_LATEST_BLOG_POST -->

<section class="home-section">
  <p class="eyebrow">The addon</p>
  <h2>SkySplat Blender Addon</h2>
  <p>Blender addon for 3D Gaussian Splatting workflows. Process drone footage, phone video, and photos into 3DGS models without leaving Blender.</p>
  <figure class="wide-figure">
    <img src="/images/node_graph_multi_video.png" alt="SkySplat node graph in Blender: two videos and a folder of photos merged into one COLMAP reconstruction and one Gaussian splat" width="1800" height="684" loading="lazy" />
    <figcaption>Two videos and a folder of photos, one COLMAP model, one splat.</figcaption>
  </figure>
  <div class="two-col">
    <div>
      <h3>New in v0.5</h3>
      <ul>
        <li><strong>Node editor</strong>: the whole pipeline as a node graph, with live logs and background runs</li>
        <li><strong>Multi-video reconstruction</strong>: several videos and photos in one COLMAP model and one splat</li>
        <li><strong>Native Gaussian splats</strong>: load the trained splat straight into the scene on Blender 5.3</li>
      </ul>
    </div>
    <div>
      <h3>Features</h3>
      <ul>
        <li>Video processing and frame extraction</li>
        <li>COLMAP integration with one camera model per source</li>
        <li>Point cloud transformation and alignment</li>
        <li>Animated cameras from COLMAP poses</li>
        <li>Brush training configuration</li>
        <li>Viewport preview</li>
      </ul>
    </div>
  </div>
  <p class="btn-row">
    <a href="/blog/skysplat-053-node-editor-native-splats/" class="btn btn-primary">v0.5.3 Release Notes</a>
    <a href="/docs/skysplat-blender-installation/" class="btn btn-outline">Installation Guide</a>
  </p>
</section>

<section class="home-section">
  <p class="eyebrow">Tutorial</p>
  <h2>SkySplat 0.5.3 Walkthrough</h2>
  <p>A video walkthrough of SkySplat 0.5.3, the current release of the Blender addon for 3D Gaussian Splatting.</p>
  <div class="video-container">
    <iframe
      src="https://www.youtube.com/embed/5XOiT-t4r2Q"
      title="SkySplat 0.5.3 Walkthrough"
      loading="lazy"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      referrerpolicy="strict-origin-when-cross-origin"
      allowfullscreen>
    </iframe>
  </div>
  <p class="btn-row">
    <a href="/docs/skysplat-blender-walkthrough/" class="btn btn-outline">Written Walkthrough</a>
  </p>
</section>

<section class="cta-box">
  <p class="eyebrow">Featured reference</p>
  <h3>The 3DGS Training Pipeline</h3>
  <p>An end-to-end reference map of 3D Gaussian Splatting, from Structure-from-Motion through the optimization loop, annotated for which stages could run natively in Blender's geometry nodes and which stay irreducible custom kernels.</p>
  <a href="/reference/3dgs-training-pipeline.html" class="btn btn-primary btn-large" target="_blank" rel="noopener">View the Pipeline Reference <span aria-hidden="true">→</span></a>
  <a href="/articles/3dgs-training-pipeline-reference/" class="btn btn-outline btn-large">Read the intro</a>
</section>

<section class="home-section">
  <p class="eyebrow">Watch</p>
  <h2>BlenderCon 2025 Talk</h2>
  <p>Watch the full presentation from BlenderCon 2025 where we showcase SkySplat's capabilities and demonstrate real-world workflows for 3D Gaussian Splatting in Blender.</p>
  <div class="video-container">
    <iframe
      src="https://www.youtube.com/embed/Q5FISs0gkiE"
      title="SkySplat at BlenderCon 2025"
      loading="lazy"
      frameborder="0"
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
      allowfullscreen>
    </iframe>
  </div>
</section>

<section class="home-section">
  <p class="eyebrow">Explore</p>
  <h2>What You'll Find Here</h2>
  <div class="card-grid">
    <a class="card" href="/blog/">
      <h3>Blog Posts</h3>
      <p>Latest insights, tutorials, and updates from the world of 3D Gaussian Splatting.</p>
      <span class="card-link">Read Blog <span aria-hidden="true">→</span></span>
    </a>
    <a class="card" href="/docs/">
      <h3>Documentation</h3>
      <p>Comprehensive guides and API documentation for all SkySplat tools and projects.</p>
      <span class="card-link">Browse Docs <span aria-hidden="true">→</span></span>
    </a>
    <a class="card" href="/articles/">
      <h3>Articles</h3>
      <p>In-depth technical articles about 3DGS research, implementation details, and best practices.</p>
      <span class="card-link">Read Articles <span aria-hidden="true">→</span></span>
    </a>
    <a class="card" href="/reference/3dgs-training-pipeline.html">
      <h3>Pipeline Reference</h3>
      <p>An end-to-end map of the 3DGS training pipeline, annotated for what could run natively in Blender's geometry nodes.</p>
      <span class="card-link">View the 3DGS Training Pipeline <span aria-hidden="true">→</span></span>
    </a>
  </div>
</section>

<section class="home-section split split-reverse">
  <div class="split-text">
    <p class="eyebrow">Background</p>
    <h2>About 3D Gaussian Splatting</h2>
    <p>3D Gaussian Splatting is a revolutionary technique for real-time rendering of photorealistic 3D scenes. Unlike traditional mesh-based approaches, 3DGS represents scenes as collections of 3D Gaussian functions, enabling:</p>
    <ul>
      <li><strong>Ultra-fast rendering</strong> with real-time performance</li>
      <li><strong>Photorealistic quality</strong> from novel viewpoints</li>
      <li><strong>Efficient storage</strong> and transmission</li>
      <li><strong>Easy integration</strong> with existing 3D pipelines</li>
    </ul>
    <p><a href="/articles/understanding-3dgs-fundamentals/">Understand the 3DGS fundamentals <span aria-hidden="true">→</span></a></p>
  </div>
  <div class="split-media">
    <div class="hero-image-container">
      <div class="progressive-image-wrapper" data-lazy="true">
        <img class="img-small" src="/images/pumproom_7000_small.png" alt="Pumproom Interior 3DGS" />
        <img class="img-large" data-src="/images/pumproom_7000_medium.png" alt="Pumproom interior captured as a 3D Gaussian Splatting scene" />
      </div>
    </div>
  </div>
</section>

<section class="home-section">
  <div class="hero-image-container">
    <div class="progressive-image-wrapper" data-lazy="true">
      <img class="img-small" src="/images/sky_island_1_small.png" alt="3D Gaussian Splatting Scene" />
      <img class="img-large" data-src="/images/sky_island_1_large.jpg" alt="3D Gaussian Splatting scene rendered in Blender" />
    </div>
  </div>
</section>

<section class="home-section">
  <p class="eyebrow">Next steps</p>
  <h2>Getting Started</h2>
  <ol class="steps">
    <li><a href="/blog/"><strong>Explore the Blog</strong></a><span>Start with our latest posts about 3DGS techniques</span></li>
    <li><a href="/docs/"><strong>Check the Documentation</strong></a><span>Learn how to use SkySplat Blender addon</span></li>
    <li><a href="/articles/"><strong>Read Technical Articles</strong></a><span>Dive deep into implementation details</span></li>
    <li><a href="https://github.com/kyjohnso/skysplat_blender" target="_blank" rel="noopener noreferrer"><strong>Join the Community</strong></a><span>Contribute to our open-source projects</span></li>
  </ol>
  <p class="home-closing"><em>SkySplat is an open-source project dedicated to making 3D Gaussian Splatting accessible to artists, researchers, and developers worldwide.</em></p>
</section>
