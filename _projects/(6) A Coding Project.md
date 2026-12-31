---
name: Coding
tools: ["C#", Html, Markdown]
image: [https://raw.githubusercontent.com/Seerow0/-MK-II-Nicholas-J-Website-/main/gifs/code-frustration(2).gif](https://raw.githubusercontent.com/Seerow0/-MK-II-Nicholas-J-Website-/main/gifs/code-frustration(2).gif)
description: Unity Coding Scripts
---

# Unity C# Scripts

A collection of C# scripts I've written for Unity projects, organized by functionality. Click any script below to expand the code.

* TOC
{:toc}

---

## UI, Menus & Display

<details>
<summary><strong>Music Slider</strong> (<code>ChangeMusicVolume.cs</code>)</summary>

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI; 

public class ChangeMusicVolume : MonoBehaviour {

	public Slider Volume;
	public AudioSource myMusic;
	
	// Update is called once per frame
	void Update () {
		myMusic.volume = Volume.value;
	}
}
