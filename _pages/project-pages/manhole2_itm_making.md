---
description: "Design process and technical pipeline of Into the Manhole, a 6DoF VR narrative - IMXD Lab, IDC School of Design, IIT Bombay"
title: "Making of <span>Into the Manhole</span>"
excerpt: Design process and technical pipeline of the 6DoF VR narrative
layout: manholeprojectspage
selected: "false"
homepage: "false"
fullpage: "no"
active: "no"

og_image: /assets/img/projects/manholeproject/manhole2_teaser_small.jpg

header:
  image: /assets/img/projects/ManholeVR/itm_making_header.jpg
  image_description: "A cardboard ring around a revolving chair on the motion capture floor, with floor marks and a ladder behind it"
  og_image: /assets/img/projects/manholeproject/manhole2_teaser_small.jpg
  teaser: /assets/img/projects/ManholeVR/View from manhole.jpg
tags: VR Research

banner_image1:

team_members: "Jayesh Pillai | Abhishek Verma | Shiva Teja Banda | Ananda Bathena"
team_members_align: "text-left"

permalink: /projects/itm-making
# Shared with the team by direct link only: kept out of the projects collection (so no Previous/Next button
# on other project pages points here) and out of the sitemap. Settings below match the project-page defaults.
sitemap: false
author_profile: false
share: false
redirect_from: /projects/manholevr
---

<style>
/* Styles for this page only: Into the Manhole colours */
.layout--manholeprojectspage { --gold: #cc9200; --gold-dark: #8f6600; --pink: #fcd5ce; --brown: #332222; }
.layout--manholeprojectspage .page__content a,
.layout--manholeprojectspage .page__content a:visited { color: var(--gold); }
.layout--manholeprojectspage .page__content a:hover,
.layout--manholeprojectspage .page__content a:focus,
.layout--manholeprojectspage .page__content figcaption a:hover { color: var(--gold-dark); }
.layout--manholeprojectspage .page__content .people__item-title a { color: inherit; }
.layout--manholeprojectspage .page__content .people__item-title a:hover { color: var(--gold); }
.layout--manholeprojectspage .masthead a:hover,
.layout--manholeprojectspage .greedy-nav a:hover,
.layout--manholeprojectspage .greedy-nav .hidden-links a:hover,
.layout--manholeprojectspage .new-nav a:hover,
.layout--manholeprojectspage .new-nav .hidden-links a:hover { color: var(--gold); }
.layout--manholeprojectspage .navicon,
.layout--manholeprojectspage .navicon::before,
.layout--manholeprojectspage .navicon::after,
.layout--manholeprojectspage .greedy-nav__toggle:hover .navicon,
.layout--manholeprojectspage .greedy-nav__toggle:hover .navicon::before,
.layout--manholeprojectspage .greedy-nav__toggle:hover .navicon::after { background: var(--brown); }
.layout--manholeprojectspage a:focus,
.layout--manholeprojectspage button:focus { outline-color: var(--gold); }
.layout--manholeprojectspage .screen-reader-shortcut { color: var(--gold-dark); }
.layout--manholeprojectspage ::selection { background: var(--pink); }

.layout--manholeprojectspage .page__title span { color: var(--gold); }
.page__content .itm-note { padding: 0.6em 0.9em; border-left: 3px solid #cc9200; background: #fdf3f1; font-size: 0.85em; }
.page__content .itm-video { display: block; width: 100%; height: auto; background: #000; }
/* Header photo: full width. On desktop the same slice shows at every size: from just above the ladder to a little below the front rim of the ring. Phones and portrait screens show the whole photo. */
.layout--manholeprojectspage .page__hero-image { display: block; width: 100%; height: auto; max-height: max(36vw, 50vh); object-fit: cover; object-position: center 8%; }
.page__content .itm-rule { height: 1px; margin: 3em 0 0; border: 0; background-color: #fcd5ce; }
.page__content h3 { margin-top: 1.4em; font-size: 0.9em; }
.page__content h2 + h3 { margin-top: 0.6em; }

/* Rows of three pictures, lettered (a) to (c) */
.page__content .itm-row { display: flex; gap: 0.6em; margin: 1em 0 0; }
.page__content .itm-row > div { flex: 1 1 0; min-width: 0; }
.page__content .itm-row > div { position: relative; }
.page__content .itm-row-2 { max-width: 66%; margin-left: auto; margin-right: auto; }
.page__content .itm-row img { display: block; width: 100%; }
.page__content .itm-tag { position: absolute; top: 0.4em; left: 0.4em; min-width: 1.5em; padding: 0.1em 0.35em; border-radius: 2px; background: rgba(255,255,255,0.9); color: #332222; font-size: 0.7em; font-weight: bold; line-height: 1.4; text-align: center; }
.page__content figcaption b { color: #332222; }
.page__content .itm-row p { margin: 0.3em 0 0; color: #646769; font-size: 0.75em; line-height: 1.4; text-align: center; }

/* Flowcharts */
.page__content .itm-flow { display: grid; grid-template-columns: repeat(5, 1fr); gap: 1em 2em; margin: 1em 0; padding: 0; list-style: none; }
.page__content .itm-flow.itm-flow-4 { grid-template-columns: repeat(4, 1fr); }
.page__content .itm-flow li { position: relative; display: flex; flex-direction: column; justify-content: center; gap: 0.5em; margin: 0; }
.page__content .itm-flow li:not(:last-child)::after { content: "\2192"; position: absolute; top: 50%; right: -1.6em; width: 1.2em; text-align: center; transform: translateY(-50%); }
.page__content .itm-box { display: flex; flex: 1; flex-direction: column; align-items: center; justify-content: center; padding: 0.6em; border: 1px solid #332222; border-radius: 3px; font-size: 0.75em; line-height: 1.4; text-align: center; }
.page__content .itm-flow .itm-box { font-size: 0.95em; }
.page__content .itm-tools { display: grid; grid-template-columns: repeat(3, 1fr); gap: 0 1.5em; margin: 1em 0; }
.page__content .itm-tools > div { display: flex; flex-direction: column; }
.page__content .itm-tools p { margin: 0 0 0.6em; text-align: center; }
.page__content .itm-tools .itm-box { flex: 0 0 auto; min-height: 5em; }
.page__content .itm-tools .itm-down { padding: 0.2em 0; text-align: center; }
.page__content .itm-tools .itm-last { margin-top: auto; }
.page__content .itm-tools .itm-engine { grid-column: 1 / -1; min-height: 0; background-color: #332222; color: #fff; }
@media (max-width: 600px) {
  .page__content .itm-rule { margin-top: 1.5em; }

  /* Flowcharts run downwards */
  .page__content .itm-flow, .page__content .itm-flow.itm-flow-4 { grid-template-columns: 1fr; gap: 1.4em; max-width: 17em; margin: 1em auto; }
  .page__content .itm-flow li { flex-direction: row; }
  .page__content .itm-flow li:not(:last-child)::after { content: "\2193"; top: 100%; right: 0; width: 100%; line-height: 1.4rem; transform: none; }
  .page__content .itm-flow .itm-box { padding: 0.4em 0.6em; }

  /* Pipeline: keep the three columns level */
  .page__content .itm-tools { gap: 0 0.5em; }
  .page__content .itm-tools p { display: flex; align-items: flex-end; justify-content: center; min-height: 3em; line-height: 1.4; }
  .page__content .itm-tools .itm-box { min-height: 7.5em; padding: 0.4em 0.2em; }
  .page__content .itm-tools .itm-engine { min-height: 0; padding: 0.6em; }

  .page__content .itm-row { gap: 0.3em; }
  .page__content .itm-row-2 { max-width: none; }
}
.page__content table th { background-color: #fcd5ce; border-bottom-color: #e6b8b0; }
.layout--manholeprojectspage .page__content tr:hover { background: #fdf3f1; }
</style>

<p class="itm-note">We're still adding to this page, so some sections may change.</p>

These are our notes on how we made [Into the Manhole](/projects/into-the-manhole), a 13-minute 6DoF VR narrative about manual scavenging in India. It follows Amitabh, a young law graduate who becomes a manual scavenger, on the day he goes into an unsafe sewer to clear a blockage. We started production in February 2024 and finished the Hindi version that October. It was first shown in full in November, at Visual Discourse 2024, IIT Bombay, and the English version followed in March 2025.

You watch it standing up, and you can walk around while the story plays out around you. You aren't a character in it, and nothing you do changes what happens. It works best in a 5 × 5 metre space, though 3.5 × 3.5 metres is enough.

<figure class="align-center" style="width:100%;">
  <img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/View from manhole.jpg" alt="Two men looking down into an open manhole, seen from inside it">
  <figcaption>Looking up at the street from inside the manhole.</figcaption>
</figure>

## Production Pipeline

We used quite a few tools along the way, and everything came together in Unreal Engine (Fig. 1).

<figure style="display:block;">
  <div class="itm-tools">
  <div>
    <p>3D Assets</p>
    <div class="itm-box"><strong>Modelling and UV unwrapping</strong>Maya, Blender</div>
    <div class="itm-down">&darr;</div>
    <div class="itm-box itm-last"><strong>Texturing</strong>Photoshop, Substance Painter</div>
    <div class="itm-down">&darr;</div>
  </div>
  <div>
    <p>Characters and Animation</p>
    <div class="itm-box"><strong>Characters</strong>MetaHuman Creator, Mixamo</div>
    <div class="itm-down">&darr;</div>
    <div class="itm-box itm-last"><strong>Motion and face capture</strong>Xsens, Manus, Live Link Face</div>
    <div class="itm-down">&darr;</div>
  </div>
  <div>
    <p>Audio</p>
    <div class="itm-box"><strong>Recording</strong>Dialogue and sounds</div>
    <div class="itm-down">&darr;</div>
    <div class="itm-box itm-last"><strong>Sound editing</strong>Logic Pro</div>
    <div class="itm-down">&darr;</div>
  </div>
  <div class="itm-box itm-engine"><strong>Unreal Engine</strong></div>
  </div>
  <figcaption><b>Fig. 1.</b> Tools used for each part of the production.</figcaption>
</figure>

<hr class="itm-rule">

## Story and Screenplay

The story comes from Abhishek Verma, who has long worked with themes of caste, labour and social injustice. It is fiction, but it draws on real incidents in which sanitation workers were injured or killed after being made to clean sewers and manholes without protection. For research we went through public government information, RTI filings and news reports, and also did our own work on the ground.

We had already told this story once, in the animated short film [Manhole](/projects/manhole-short-film). In VR we lost camera angles and cuts, and the viewer could be standing anywhere. So the screenplay, written in Final Draft, was built around the space and where the characters are in it, using movement and sound to draw attention to each moment.

<hr class="itm-rule">

## Environment and Characters

The story takes place in a back alley in Delhi and in the manhole below it. We already had the environment and most of the assets from the short film, so we optimised those for VR and re-modelled some from scratch in Blender and Maya. The smaller background props came from Sketchfab, CGTrader, the Unreal Marketplace and Quixel Megascans.

{% comment %}Almost everything was UV unwrapped by hand. {% endcomment %}We made the textures in Substance Painter and Photoshop, and built the materials in Unreal Engine 5.2. Fig. 2 shows the steps each asset went through.{% comment %} Props that appear many times share the same material with small variations.{% endcomment %}

<figure style="display:block;">
  <ol class="itm-flow">
    <li><span class="itm-box">3D modelling</span></li>
    <li><span class="itm-box">Retopology</span></li>
    <li><span class="itm-box">UV unwrapping</span></li>
    <li><span class="itm-box">Texturing</span></li>
    <li><span class="itm-box">Texture baking</span></li>
  </ol>
  <figcaption><b>Fig. 2.</b> How each asset was made.</figcaption>
</figure>

We made the main characters in MetaHuman Creator. The pedestrians are a mix of MetaHumans and Mixamo characters, some animated with our own motion capture and others with Mixamo's animations.

<hr class="itm-rule">

## Performance Capture

### Motion capture

We shot all the motion capture at the IMXD Lab with two professional actors, Adarsh Kumar and Aniruddha Deodhar. They wore an Xsens suit with Manus gloves, and we recorded in Xsens MVN Animate (Fig. 3 and Fig. 4). We recorded them one at a time, even for scenes where their characters appear together, and the shoot went on for several days.{% comment %} One session lasted almost 21 hours.{% endcomment %}

<figure style="display:block;">
  <div class="itm-row">
    <div style="flex-grow: 1.150;"><img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/mocap_1.jpg" alt="An actor in a motion capture suit looking at a circle marked on the lab floor"><span class="itm-tag">a</span></div>
    <div style="flex-grow: 0.979;"><img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/mocap_2.jpg" alt="The same pose on a digital skeleton in the motion capture software"><span class="itm-tag">b</span></div>
    <div style="flex-grow: 1.053;"><img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/mocap_3.jpg" alt="The character in the same pose, looking into the manhole on the street"><span class="itm-tag">c</span></div>
  </div>
  <figcaption><b>Fig. 3.</b> Motion capture. <b>a</b> The actor in the suit. <b>b</b> The same take in the capture software. <b>c</b> The final character in Unreal Engine.</figcaption>
</figure>

<figure style="display:block;">
  <img class="itm-video" src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/mocap.gif" alt="Animation: an actor in a motion capture suit, the same movement in the capture software, and the character in the finished scene">
  <figcaption><b>Fig. 4.</b> A motion capture take.</figcaption>
</figure>

### Staging the scenes

For the street scene, we marked the manhole and the props on the floor (Fig. 3a). The descent into the manhole was harder. The actor climbed down a real ladder from the first floor to the ground floor while it was held upright, and there was little room to rehearse. For the underwater movements, the actor lay with their stomach on the seat of a revolving chair, and we corrected the motion later during cleanup. The manhole wall was a ring of cardboard, which you can see in the photo at the top of this page. Fig. 5 shows more of the setup.

<figure style="display:block;">
  <div class="itm-row itm-row-2">
    <div style="flex-grow: 0.752;"><img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/staging_1.jpg" alt="Two team members fitting the motion capture suit on an actor"><span class="itm-tag">a</span></div>
    <div style="flex-grow: 0.886;"><img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/staging_3.jpg" alt="An actor in the suit and a helmet, standing on the first floor before the climb"><span class="itm-tag">b</span></div>
  </div>
  <figcaption><b>Fig. 5.</b> Staging. <b>a</b> Fitting the motion capture suit. <b>b</b> The actor at the top before the climb down.</figcaption>
</figure>

### From actor to character

We brought the recordings into Unreal Engine{% comment %} as FBX files{% endcomment %}, transferred them to the MetaHuman characters and cleaned them up there (Fig. 6).{% comment %} The two skeletons do not match, so the bones had to be mapped by hand. We did the cleanup in Sequencer.{% endcomment %} Getting the actors' movements to line up with the ladder, walls and props in the scene took a lot of trial and error. It was one of the slowest parts of the work.

<figure style="display:block;">
  <ol class="itm-flow">
    <li><span class="itm-box">Full body motion capture</span><span class="itm-box">Face capture</span></li>
    <li><span class="itm-box">Data processing</span></li>
    <li><span class="itm-box">Retargeting</span></li>
    <li><span class="itm-box">Cleanup</span></li>
    <li><span class="itm-box">Binding to the MetaHuman</span></li>
  </ol>
  <figcaption><b>Fig. 6.</b> From capture to animated character.</figcaption>
</figure>

Fingers needed the most cleanup. We went through the hand poses and adjusted them until they looked right on the characters (Fig. 7).

<figure style="display:block;">
  <div class="itm-row">
    <div style="flex-grow: 1.195;"><img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/fingers_1.jpg" alt="Captured finger data on a hand in Unreal Engine"></div>
    <div style="flex-grow: 1.189;"><img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/fingers_2.jpg" alt="Another hand pose from the captured finger data"></div>
    <div style="flex-grow: 0.622;"><img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/fingers_3.jpg" alt="A hand pose being compared with the character's hand"></div>
  </div>
  <figcaption><b>Fig. 7.</b> Cleaning up the finger data.</figcaption>
</figure>

### Face capture and dialogue

We recorded the actors' faces on an iPhone with the Live Link Face app and processed the data in MetaHuman Animator (Fig. 8 and Fig. 9). The dialogue was recorded in the same sessions, so that the lips and voice would match.

<figure style="display:block;">
  <div class="itm-row">
    <div style="flex-grow: 0.630;"><img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/facecap_1.jpg" alt="An actor during the face capture and audio recording session"><span class="itm-tag">a</span></div>
    <div style="flex-grow: 1.532;"><img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/facecap_2.jpg" alt="A grey digital head beside a panel of facial controls"><span class="itm-tag">b</span></div>
    <div style="flex-grow: 1.020;"><img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/facecap_3.jpg" alt="The finished character with the captured expression"><span class="itm-tag">c</span></div>
  </div>
  <figcaption><b>Fig. 8.</b> Face capture. <b>a</b> The actor recording face and voice. <b>b</b> Processing the face data in Unreal Engine. <b>c</b> The final character.</figcaption>
</figure>

<figure style="display:block;">
  <img class="itm-video" src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/facecap.gif" alt="Animation: an actor's face, the face data in Unreal Engine, and the finished character speaking">
  <figcaption><b>Fig. 9.</b> A face capture take.</figcaption>
</figure>


For the English version we recorded the faces and dialogue all over again, then adjusted some of the body movement to fit the new timing.

<figure class="align-center" style="width:100%;">
  <img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/studio_bts.jpg" alt="A sound studio with an iPhone on a stand and a microphone set up in front of the actor, a light, and a team member at the recording desk">
  <figcaption>Behind the scenes: recording face and dialogue in the sound studio.</figcaption>
</figure>

### Cast

| Character | Motion capture | Face and voice, Hindi | Face and voice, English |
|---|---|---|---|
| Amitabh | Adarsh Kumar | Adarsh Kumar | Gandharva Walavalkar |
| Bunty | Aniruddha Deodhar | Aniruddha Deodhar | Aniruddha Deodhar |
| Angry Uncle | Aniruddha Deodhar | G V Sreekumar | G V Sreekumar |

<hr class="itm-rule">

## Putting the Scene Together

The whole story happens in a single Unreal Engine level, with no teleportation. We placed sounds and visual cues around the scene so that viewers would notice the important moments without being told where to look.

The only interaction is at the very start. Look at the logo on the home screen and a "Start" button appears; keep looking at the button for a moment and the story begins.

We had planned to bake the lighting, but we ran into technical problems and didn't have the time. The final scene uses a mix of static and stationary lights instead. Some of the shadows behaved oddly, and we had to fix them light by light.

<figure class="align-center" style="width:100%;">
  <img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/manholeproject/ITM_img/ITM_screenshot2.jpg" alt="A worker wearing a helmet with a lamp, waist-deep in the sewer, while another man watches from the opening above">
  <figcaption>Inside the sewer.</figcaption>
</figure>

<hr class="itm-rule">

## Sound

Ananda Bathena did the sound design and background score. All the audio was made new for the Hindi and English versions, using a mix of our own recordings and library sounds. It was first worked out in Logic Pro and exported as separate tracks.

We then arranged the tracks in Unreal's Sequencer and placed them in the scene as spatial audio, so what you hear depends on where you are standing. Fig. 10 shows the full workflow.

<figure style="display:block;">
  <ol class="itm-flow itm-flow-4">
    <li><span class="itm-box">Gathering music and sounds</span></li>
    <li><span class="itm-box">Placing them on a timeline</span></li>
    <li><span class="itm-box">Rendering headlocked and position-based tracks</span></li>
    <li><span class="itm-box">Placing the tracks in Unreal Engine</span></li>
    <li><span class="itm-box">Mixing and mastering in Unreal Engine</span></li>
    <li><span class="itm-box">Testing</span></li>
    <li><span class="itm-box">Final mixing and mastering</span></li>
  </ol>
  <figcaption><b>Fig. 10.</b> Audio workflow.</figcaption>
</figure>

<hr class="itm-rule">

## Optimisation

Our assets were made for a film, and nobody was thinking about VR performance at the time. The first VR build was around 15 GB and often crashed, even on good computers. We couldn't send that to festivals, so we went back and reworked the environment and the characters.

We kept the most detail in the two main characters and in anything seen up close, and cut back elsewhere:

- **Models:** fewer polygons in the props, and simpler versions of the pedestrians
- **Textures:** from 4K down to 1K or 2K for things seen up close, and 512 pixels for the background
- **Sound:** less important sounds reduced to 8-bit
- **Effects:** heavier ones such as Lumen and bloom turned off or limited

We did lose some visual quality, mainly in the MetaHumans and the Megascans assets, but it now runs much more smoothly. We haven't reached our targets yet.

| | First build | Current build | Target |
|---|---|---|---|
| Size | 15 GB | 2.5 GB | Under 2 GB |
| Frame rate | 18–20 fps | 60–70 fps | 90 fps |

<hr class="itm-rule">

## User Study

We ran a study on how visual, audio and other cues help viewers follow a story in VR, and [published it at INTERACT 2025](https://link.springer.com/chapter/10.1007/978-3-032-05008-3_24){:target="_blank"}. Of the 36 people who took part, we could use the data from 25.

Viewers responded to visual cues much more than to sound. Sound could make them turn around quickly, but at some points in the story they didn't react to it at all. What worked best was sound and visuals together. The space itself also got people walking around and leaning in to look at things. Most of the cues did what we wanted, but people missed a few that were too subtle or overlapped with others.

<hr class="itm-rule">

## What We Learned

**Plan for VR from the start.** Reworking our film assets after the first build turned out too heavy took a lot of effort. If you are reusing assets from a film, test them in a headset early.

**Match the set to the scene.** Marking the manhole and props on the floor and using a real ladder gave the actors something to respond to. Fitting their movements to the 3D scene was still slow work, so keep time for it.

**Record face and voice together, in short takes.** Recording both in the same session helped the lips match the dialogue. Long takes were a problem, though. In some of them the mouth and tongue didn't track well, mostly when the actors were tired, and we had to shoot those again.

**Don't depend on sound alone.** People in our study sometimes missed a sound completely. If a moment matters, give them something to see as well as hear.

<hr class="itm-rule">

## Exhibitions and Awards

*Into the Manhole* is available in Hindi and English, and runs as a PC VR experience. In India, the full version was shown at Visual Discourse and IndiaJoy 2026, and a demo at Alpavirama and Techfest. It was also invited to the First Films Fest 2026. Abroad, it has been shown in France and South Korea, where many of the people who saw it did not know that manual scavenging exists.

It has received the FICCI BAF Award 2025 for Best XR Short Film, the Grand Prix Réalité Virtuelle at Courant3D 2025, and the Laval Virtual Award 2026 in the "XR for a Cause" category.

The trailer, full credits and media coverage are on the [project page](/projects/into-the-manhole). If you'd like to exhibit the work or ask us about how we made it, please [get in touch](/contact).

<figure class="align-center" style="width:100%;">
  <img src="{{ site.url }}{{ site.baseurl }}/assets/img/projects/ManholeVR/team_bts.jpg" alt="The team sitting around a table with pizza boxes, one of them still wearing the motion capture suit">
  <figcaption>Behind the scenes: the team during the motion capture shoot.</figcaption>
</figure>

<hr class="itm-rule">

## Core Team

<div class="people" style="display:grid">

  <div class="entries-grid">

  <div class="people_grid__item_4">
    <article class="people__item" itemscope="" itemtype="https://schema.org/CreativeWork">  
      <div class="people__item-teaser" style="background-image: url(/assets/img/projects/manholeproject/manhole_img_people/ITM_abhishek.png); background-size: cover;background-position: center;">
      </div>
      <h2 class="people__item-title" itemprop="headline"  style="text-align: center;"><a href="https://www.idc.iitb.ac.in/people/abhishek-verma/" target="_blank" rel="noopener">Abhishek Verma</a></h2>
      <p style="margin-bottom: 0px; text-align: center;" class="people__item-excerpt" itemprop="description">Writer & Director</p>
    </article>
  </div>

  <div class="people_grid__item_4">
    <article class="people__item" itemscope="" itemtype="https://schema.org/CreativeWork">  
      <div class="people__item-teaser" style="background-image: url(/assets/img/projects/manholeproject/manhole_img_people/ITM_jayesh.png); background-size: cover;background-position: center;">
      </div>
      <h2 class="people__item-title" itemprop="headline"  style="text-align: center;"><a href="https://www.idc.iitb.ac.in/people/jayesh-pillai/" target="_blank" rel="noopener">Jayesh Pillai</a></h2>
      <p style="margin-bottom: 0px; text-align: center;" class="people__item-excerpt" itemprop="description">VR Director</p>
    </article>
  </div>

  <div class="people_grid__item_4">
    <article class="people__item" itemscope="" itemtype="https://schema.org/CreativeWork">  
      <div class="people__item-teaser" style="background-image: url(/assets/img/projects/manholeproject/manhole_img_people/ITM_shiva.png); background-size: cover;background-position: center;">
      </div>
      <h2 class="people__item-title" itemprop="headline"  style="text-align: center;"><a href="https://homepages.iitb.ac.in/~30005958/" target="_blank" rel="noopener">Shiva Teja Banda</a></h2>
      <p style="margin-bottom: 0px; text-align: center;" class="people__item-excerpt" itemprop="description">Technical Director</p>
    </article>
  </div>

  <div class="people_grid__item_4">
      <article class="people__item" itemscope="" itemtype="https://schema.org/CreativeWork">  
        <div class="people__item-teaser" style="background-image: url(/assets/img/projects/manholeproject/manhole_img_people/ITM_ananda.png); background-size: cover;background-position: center;">
        </div>
        <h2 class="people__item-title" itemprop="headline"  style="text-align: center;"><a href="https://anandabathena.com/" target="_blank" rel="noopener">Ananda Bathena</a></h2>
        <p style="margin-bottom: 0px; text-align: center;" class="people__item-excerpt" itemprop="description">Sound Design & Background Score</p>
      </article>
  </div>

  </div>
  </div>
