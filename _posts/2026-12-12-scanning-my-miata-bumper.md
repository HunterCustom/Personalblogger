---
title: "Scanning My Miata Bumper for an AutoExe NB-02 Replica"
date: 2026-12-12 23:14:50 -0500
categories: [Miata, Bodywork]
tags: [miata, nb1, autoexe, 3d-scanning, blender, freecad]
description: "I scanned both sides of my NB1 bumper and learned why the best-looking alignment can erase the thickness of the part."
---

I thought scanning the front and back of my Miata bumper would be the easy part. Then I tried lining the scans up and the software moved the inside of the bumper onto the outside. It looked like a better fit, right up until I remembered there was supposed to be plastic between them.

The bumper I actually want for my 1999 Miata is the AutoExe NB-02. I haven't been able to find one I can buy, so I'm trying to model a replica. I started with the factory NB1 bumper because I have it in the garage and can use it to see where things need to meet the car. It also gave me something real to check the software against.

## Scanning both sides

I used an Einstar Rockit to capture the outside and the side that faces the engine bay in separate passes. I also worked with a separate scan for the mounting clips. The tabs were some of the hardest areas to capture, which is annoying because they're exactly what I don't want to eyeball later.

The tricky part was deciding what should line up. The two passes share some of the same features, but most of the inside scan is looking at the other side of the plastic. If you ask the software to match the nearest surfaces everywhere, a lot of the points it picks are close together for the wrong reason.

## Why I kept the markers in the fit

I had Claude Code work through the alignment in ScanLab, with Codex reviewing the code. The first automatic fit moved the rear scan about **7.9 mm** away from where the markers put it. That's a lot more than the distance between the inside and outside of the bumper wall.

The version I kept used 12 markers visible in both scans and only matched surface patches that both passes had actually seen. It didn't rescale either scan. In the resulting alignment, the markers came in at about **0.60 mm RMS** and the inside surface sat roughly **2.9 mm** behind the outside in the area we checked. It also looked like the bumper flexed a little between passes, so I'm keeping those numbers as checks on the scan rather than treating them as a guarantee that every tab is in exactly the right place.

I kept the original scans and saved the alignment separately. That way I can work on the model without baking every guess into the only copy I have.

## Bringing the clips into Blender

I used Blender to get the mounting-clip scan close to the front scan, then used CloudCompare to fine-tune the fit. That was a different job from lining up the inside and outside: here I was matching areas where both scans saw the same surface.

CloudCompare reported about **0.38 mm RMS** on the matched sample. I brought the result back into Blender and checked the tabs, center mounting area and side-marker opening from more than one angle. Some of the overlapping areas looked patchy because the surfaces were sitting so close together. I left the scans as separate objects so I can inspect either one without trying to turn them into one clean mesh right away.

## The first CAD version still looks like a stock bumper

The first FreeCAD mockup has the basic three-opening layout, but looking at it next to the AutoExe photos, it still feels like a stock bumper with different holes. On the real NB-02, the side ducts, center opening and lower chin flow into each other. That's the part I want to get right before worrying about mounting tabs or how to split it up for printing.

For the next version I'm keeping the stock scan handy for the edges that have to meet the car, then rebuilding the visible lower section from its own curves. I haven't printed or test-fit anything yet. For now, having the scans lined up means I can change the shape without having to guess where the factory bumper actually was.
