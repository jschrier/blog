---
title: "Feuerzangenbowle Zuckerhut Designs, Revisited"
date: 2026-12-23
tags: sculpture art german gpt6 3dprinting
---

Three years ago, [Crayonfou](https://crayonfou.com) and I [speculated on whimsical designs for feuerzangenbowle sugar cones]({{ site.baseurl }}{% post_url 2023-12-16-Feuerzangenbowle-Zuckerhut-Designs %}).  In the intervening years, we would bring it up in conversation, **but this year, we made it a reality...**

# Candidates

**Know thy audience:**  We eliminated a few candidates that were too obscure:

- [Giordano Bruno](https://en.wikipedia.org/wiki/Giordano_Bruno): OUT! Only history of science nerds would know about him.
- [Joan of Arc](https://en.wikipedia.org/wiki/Joan_of_Arc): Hard to display figure in a low relief
- [San Lorenzo, Deacon and Martyr](https://en.wikipedia.org/wiki/Saint_Lawrence): Only a [Florentine](https://it.wikipedia.org/wiki/Mercato_Centrale_%28Firenze%29#Il_mercato_di_San_Lorenzo) (like my buddy Mauro) or an aficionado of saints would catch this.

**This left the leading candidates:**
- [Thích Quảng Đức](https://en.wikipedia.org/wiki/Th%C3%ADch_Qu%E1%BA%A3ng_%C4%90%E1%BB%A9c) - aka, self-immolating Vietnamese antiwar monk
- [Library of Alexandria](https://en.wikipedia.org/wiki/Library_of_Alexandria)
- Paris Skyline: [Paris Is Burning](https://en.wikipedia.org/wiki/Paris_Is_Burning_%28film%29) and [events of Fall 2026](https://en.wikipedia.org/wiki/2026_French_civil_unrest)
- [Dresden Skyline](https://en.wikipedia.org/wiki/Dresden#/media/File:Elberadweg-pano-DSC06346_Dresden_Altstadt_bei_Nacht.jpg): In honor of my neighbor, [Kurt Vonnegut](https://en.wikipedia.org/wiki/Slaughterhouse-Five), but ultimately not fabricated because hardly anyone knows what the skyline looks like (hint: Frauenkirche)

# General Workflow

- In a chat session, iterate with image generation on a few designs (typically did this with GPT-6.2-Sol)

<div style="display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 0.75rem; align-items: center;">
  <img src="/blog/images/2026/12/24/Monk.png" alt="Sugar cone design based on Thích Quảng Đức">
  <img src="/blog/images/2026/12/24/Alexandria.png" alt="Sugar cone design based on the Library of Alexandria">
  <img src="/blog/images/2026/12/24/skylines.png" alt="Paris and Dresden skyline sugar cone designs" style="grid-column: 1 / -1;">
</div>

- Kick the promising images into Codex (GPT-6.2-Astra), with instructions:

> The project goal is to create 3d-printed, 1-piece mold that can be used to create sugar castings.  This requires making pronounced features, no fine details. 
> 
> To achieve this: create 3d models for the positives as no-undercut designs, based on the following reference images.  Outputs should be STL files.   The image attached gives a visual reference for the goal, but you'll need to simplify the output to make it feasible.
>
> *after accepting the design* Very good. Now create the corresponding negatives to be used as molds.  The final intended volume will be 180 mL

- My first iteration with the monk and library required some tweaking; a typical zuckerhut has 160-190 mL volume, so I had it extend the base...but then to test it without wasting much sugar, I had this cut to half height. I fabricated these to prove the principle.

- I did the skylines as a second pass, going direct to 180 mL (*prompt above is from that second iteration*)

![Paris and Dresden skyline molds for 180 mL sugar castings](/blog/images/2026/12/24/City-molds-180mL.png)

- 3D-print the molds in PLA on the ole MK3S+.  In the first round (monk & library) I used adaptive slicing with the intent to get more detail, but after seeing the casting results gave it more thought:  granulated sugar is not so fine, and so 0.2 mm layer slicing is fine for this purpose (used for Paris, never printed Dresden)
    - **Download STLs:** [Monk half-height mold](/blog/images/2026/12/24/Monk-half-mold.stl), [Alexandria half-height mold](/blog/images/2026/12/24/Alexandria-half-mold.stl), [Paris 180 mL mold](/blog/images/2026/12/24/Paris-180mL-mold.stl), and [Dresden 180 mL mold](/blog/images/2026/12/24/Dresden-180mL-mold.stl).

- Spray molds with cooking spray (as a mold release).[^mold-release] Mix 1 cup table sugar + 1 teaspoon water, and ram it into the molds using a cocktail muddler.  I found the best approach for the narrow features was to sprinkle the sugar in and finger press it, before proceeding to subsequent fill.  These will be filled to the brim.

- After you've sufficiently compacted things, immediately tap it out onto a plate and allow to dry for 24 hours+

- Use as normal:  Suspend on a baker's steel cooling rack over your feuerzangenbowle, douse with high-proof rum, and light it on fire to amaze your friends.  Then drink it.

![Paris skyline sugar casting aflame over the Feuerzangenbowle](/blog/images/2026/12/24/paris-on-fire.jpg)

*Success! Live-action shot taken by [Elizabeth Thrall](https://scholar.google.com/citations?user=i83RsVAAAAAJ&hl=en&oi=ao)*

# Thoughts for next time

- **Reflection:** I'm really pretty amazed at how well this worked out.  Obviously image generation has vastly improved since 2023, but what astounded me was that GPT-6 could generate decent 3d models from the images. 
- Lettering did not come out well on the library or monk---probably just omit them in a future design.  Similarly, the "PARIS" letters on the skyline were inconsistent, and could probably be omitted.
- The figure of the monk was not as pronounced as I would have liked, and could use a deeper relief. I did a bit of fiddling on this but never printed it.
- Paris was a real winner, but perhaps make the Arc de Triomphe & Notre Dame bigger. 

[^mold-release]: I don't know if this is strictly necessary, as I never tried the control experiment.
