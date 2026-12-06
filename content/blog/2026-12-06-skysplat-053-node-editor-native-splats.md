+++
title = "SkySplat 0.5.3: A Node Editor, Multi-Video Splats, and Native Gaussian Splats in Blender 5.3"
date = 2026-12-06
description = "SkySplat 0.5 turns the 3D Gaussian Splatting pipeline into a Blender node graph, merges several videos and photos into one COLMAP model and one splat, and 0.5.3 loads the result as a native Gaussian splat in Blender 5.3."
[taxonomies]
categories = ["release", "blender", "3dgs"]
tags = ["release", "skysplat", "blender", "gaussian-splatting", "colmap", "brush", "node-editor", "multi-video"]
[extra]
author = "kyjohnso"
image = "images/indycar_splat_cleaned_card.jpg"
image_alt = "3D Gaussian splat of a 1911 Indy car in the Blender viewport, built with SkySplat from two phone videos and nine photos"
+++

[SkySplat 0.5.3](https://github.com/kyjohnso/skysplat_blender/releases/tag/v0.5.3) is out. The whole pipeline is now a node graph, several videos and photos can go into one splat, and on Blender 5.3 the trained splat loads straight into the scene as a native Gaussian splat, with no other addon needed.

<!-- more -->

I haven't written a release post since 0.4.0, so this one covers the whole 0.5 series: the node editor and multi-video reconstruction from 0.5.0, a Windows fix in 0.5.1, and the new Load Splat node in 0.5.3.

<img src="/images/indycar_splat_cleaned.jpg" alt="3D Gaussian splat of a 1911 Indy car in the Blender viewport, built from two phone videos and nine photos" loading="lazy">

*One splat from two phone videos (one landscape, one portrait) and nine DSLR photos, reconstructed together.*

If you would rather watch than read, there is a [video walkthrough of 0.5.3](https://youtu.be/5XOiT-t4r2Q):

<div class="video-container">
  <iframe src="https://www.youtube.com/embed/5XOiT-t4r2Q" title="SkySplat 0.5.3 Walkthrough" loading="lazy" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</div>

## The pipeline is a node graph now

SkySplat has a new editor type called "SkySplat". Each step of the pipeline is a node: a video or a folder of photos, frame extraction, COLMAP reconstruction, alignment, cameras, and Brush training. You connect them and run them from left to right.

<img src="/images/node_graph_multi_video.png" alt="SkySplat node graph in Blender: two videos and a folder of photos merged into one COLMAP reconstruction and one Gaussian splat" loading="lazy">

Add nodes with **Shift+A**, or drag a link into empty space to search the nodes that fit that socket. COLMAP and Brush run in the background, so Blender stays responsive while they work. Each node has a live log, a button that opens its output folder, and a Stop button.

<img src="/images/node_colmap_log.jpg" alt="Live COLMAP log in Blender's text editor next to the SkySplat node graph" loading="lazy" style="max-width: 70%;">

The sidebar (N-menu) panels from earlier versions still work, but they are legacy now and will be deprecated. New features go into the nodes.

## Several videos and photos in one splat

In the [April update](/blog/skysplat-update/) I said I wanted to combine videos of the same scene shot on different cameras. That is the main feature of 0.5.

The **Merge Frames** node takes any number of sources and builds a single COLMAP reconstruction from them. Each source gets its own camera model, so you can mix landscape and portrait clips, or clips from different phones. A **Frames Folder** node brings in still photos, and **Per-Image Cameras** gives every photo its own camera model for sets shot with mixed cameras or zooms.

The **COLMAP Cameras** node then creates one keyframed Blender camera per video, and one per photo when Per-Image Cameras is used.

<img src="/images/node_camera_motion_paths.jpg" alt="Camera paths of two videos around a COLMAP point cloud of the car in Blender, with still-photo cameras placed around it" loading="lazy">

*Both video cameras' paths around the car, shown with Blender's motion paths, plus the still-photo cameras.*

If you want to try it without shooting anything, the example data for the car above (two phone videos and nine photos) is at [1911_indycar_example.zip](https://skysplat.net/1911_indycar_example.zip) (350 MB), and the [README](https://github.com/kyjohnso/skysplat_blender#node-workflow-walkthrough) walks through the graph step by step.

## Align before you train

**Transform COLMAP** shows the COLMAP point cloud in the viewport under an empty. Move, rotate, and scale the empty until the scene sits where you want it, then click Run to bake that transform into the model. Everything after that node uses the aligned model, including the cameras and the training data.

<img src="/images/node_transform_object.png" alt="Transform COLMAP node taking its transform from an object in the Blender viewport" loading="lazy" style="max-width: 40%;">

The payoff comes at the end: because the model was aligned before training, the splat comes out in the same coordinates as the point cloud and the cameras.

## Native Gaussian splats in Blender 5.3

Blender 5.3 can display Gaussian splats on its own, and SkySplat 0.5.3 uses that. Connect **Brush Train** to the new **Load Splat** node and click Run. The splat appears in the scene as a native Blender Gaussian splat, already lined up with the COLMAP cameras.

- It loads the latest training iteration by default. After a run the node lists every exported iteration; choose another and Run again to swap it in.
- Running it again replaces the previous splat and keeps its position and collection. Edits you made to that splat, such as deleted floaters, are lost, so choose your iteration before you clean up.
- Load Splat needs Blender 5.3 or newer. On older versions, use **Splat Output**, which lists the `.ply` files so you can import them with a splat addon as before.

A raw splat usually brings the surroundings along with it. Since the splat is a regular Blender object, cleanup is ordinary Edit Mode work: select the points you don't want and delete them.

<img src="/images/indycar_splat_raw.jpg" alt="Raw Gaussian splat in Blender including the surrounding museum and stray floaters" loading="lazy">

*The raw splat: the whole room came along.*

<img src="/images/indycar_splat_cleaned_side.jpg" alt="Cleaned Gaussian splat of the 1911 Indy car from the side in the Blender viewport" loading="lazy">

*After selecting everything outside the platform from the top view and deleting it.*

## Fixes

- **Brush training died instantly on Windows** when Blender was started from the Start menu or a desktop shortcut ([#65](https://github.com/kyjohnso/skysplat_blender/issues/65)). Brush was trying to write a cache into Blender's read-only install folder. It now always runs in `~/skysplat_workspace/brush_cache/`. This was fixed in 0.5.1.
- **The first node in a new SkySplat tree appeared as a speck far from the cursor.** Adding a node to an empty tree now resets the view to normal zoom first.
- Transform COLMAP keeps cameras aligned with the points when the transform includes scale.
- Merged multi-video datasets are no longer empty on Windows.

Thanks to everyone who filed these. The [issue tracker](https://github.com/kyjohnso/skysplat_blender/issues) is still the best way to reach me when something breaks.

## Why there is no 0.5.2

This release is numbered 0.5.3 after Blender 5.3, the version that added native splats. SkySplat's version numbers don't follow Blender's in general.

## Known limitations

- The Brush Train log stays empty while training runs, because Brush only prints progress to a terminal. Turn on **With Viewer** to watch training.
- Blender has one render resolution per scene, so portrait and landscape cameras from one model are all drawn with the same frame shape. Their positions and orientations are correct.
- Separately reconstructed COLMAP models can't be combined yet.
- Nodes run one at a time, so run the graph from left to right.

## Get it

Download the zip for your platform from the [0.5.3 release page](https://github.com/kyjohnso/skysplat_blender/releases/tag/v0.5.3). If you have an older version, remove it in Blender's add-on preferences first, then install the new zip. Projects, node trees, and settings from 0.5.x carry over.

Load Splat needs Blender 5.3. The rest of SkySplat works on Blender 5.0 or newer, and Blender 4.x should also work. The [installation guide](/docs/skysplat-blender-installation/) covers COLMAP and Brush setup.

If you make something with it, I'd love to see it. Link the [GitHub project](https://github.com/kyjohnso/skysplat_blender) or tag me on [Reddit](https://www.reddit.com/user/kyjohnso/).

Happy Splatting Everyone!
