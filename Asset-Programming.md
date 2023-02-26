Asset Programming Documentation

# **_UI System_**

## _**Introduction**_

I will advice you to go learn the basics of Unity UI before proceeding:

[START MENU in Unity](https://youtu.be/zc8ac_qUXQY)

[A Beginner Guide to TEXTMESHPRO (Unity UI Tutorial)](https://youtu.be/bR0clpZvjXo)

## **_Using the UI System_**

![](https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FWEIWvBYF2x7tPECwbK3a%2Fuploads%2FbvSOzSckx2owpXvj48OA%2FUI%20System.png?alt=media&token=b5871ca8-5650-4365-b2a4-f7589faa5640)

All the UI prefabs you will need can be found in this location

**_First time use_**

![](https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FWEIWvBYF2x7tPECwbK3a%2Fuploads%2FaPHaqtSRUvnTSS9BH3CM%2FUI%20System%20Start.png?alt=media&token=5a593047-b0bf-4c58-9455-c2f02d5f7e6e)

The UI System prefab should be dragged to the first scene in the game. All menu prefabs should be dragged into the "Menu Prefabs".


### **_Code Examples_**

Simple way to open a menu: MenuCassName.Open(Action OnOpened = null);

>  MainMenu.Open();
>  
>  or 
>  
>  MainMenu.Open("A void Function or lambda");

Simple way to close a menu : : MenuCassName.Close(Action OnClosed= null);

> MainMenu.Close();
> 
> or  
> 
> MainMenu.Close("A void Function or lambda");

## **_Editing UI Menu_**

![](https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FWEIWvBYF2x7tPECwbK3a%2Fuploads%2Fxy9cwt7X6EwCpC9Dx38Y%2FUI%20System%20Editing.png?alt=media&token=97ad01fc-a0b8-42d0-8f3f-17d3b22809ef)

* Drag the Menu Prefab into the scene
* You can see all the properties in the inspector
* Now you can edit the Image and location of UI components

# **_Audio System_**

## **_Introduction_**

I will advice you to go learn the basics of Unity Audio before proceeding

[Introduction to AUDIO in Unity](https://youtu.be/6OT43pvUyfY)

## **_Using the Audio System_**

## _**Locate the Audio System**_

![](https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FfaA0Vdh8RMwK4fAuHENq%2Fuploads%2FOoJG1A5dW8JsebGhyLRu%2FLoaction.png?alt=media&token=2daffdde-d10b-4c2a-9107-c0eae61b539f)

**_Drag the Audio Manager to the first scene_**

![](https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FfaA0Vdh8RMwK4fAuHENq%2Fuploads%2FTOJ51TvyK7DDUBd2XCAm%2FScene%20View.png?alt=media&token=54debc2f-ad7d-4e25-ac1d-6d49a4afa508)

* Music Bank - Audio Bank
* Sfx Bank (Sound Effect) - Audio Bank
* Music Player -  Audio source
* SoundEffect Player - Audio source 

> Make sure all required components are dragged in place to avoid error.

## **_Audio Bank_**

![](https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FfaA0Vdh8RMwK4fAuHENq%2Fuploads%2FRgHPn1QLhIkAIG8BMaCT%2FSimilar.png?alt=media&token=e85a1e41-dee5-49a8-afd7-c02745ba82bc)

* A single data in the audio bank contains - > ID (Audio ID), Audio Clip and Info
* The ID is very **important** and needs to be unique per data, this is used for getting the audio clip in code
* The Audio Clip is a reference to the audio clip asset, this can be dragged in or selected by clicking on the white circle dot on the right the field.
* The Similar Audi Clip is a reference to the audio clip array. Used for audio with random sounds
* The Info text field is useful for providing little information about the audio if necessary

> The audio bank will give error if there are more than one data with the same ID.
> The audio bank single data box will be red if it has no audio clip.
> Make sure you put music in music bank & sound effects in Sfx bank!!!

### **_Get Audio from bank_**

` // AudioManager.GetMusicClip(string audioID)`
 
  `// AudioManager.GetSoundEffectClip(string audioID)`

## **_Code Examples_**

### **_Play Music_**

`// AudioManager.PlayMusic(string audioID, bool loop = true)`

### **_Pause, Resume, Stop Music_**

`// AudioManager.PauseMusic()`

`// AudioManager.ResumeMusic()`

`// AudioManager.StopMusic()`

### **_Change Music with fade_**

`// AudioManager.ChangeMusicWithFade(string audioID, bool loop = true, float speed = 0.05f)`

### **_Blend between two music_**

`// AudioManager.BlendTwoMusic(string startAudioID, string nextAudioID, bool loop = true)`

### **_Play Sound Effect_**

`// AudioManager.PlaySoundEffect(string audioID, bool randomPitch = false)`

## **_3D Audio_**

Watch this video to understand the basics of Unity 3D Audio

[Audio Only Be Heard in a Certain Radius/Distance - Unity 3D Sound](https://youtu.be/LrchScd806w)

* Add the **Audio3D** script to your gameobjects, it will automatically add an audio source component
* You need to set the audio source component -> **Spatial Blend = 1;**
* You also need to edit the 3D Sound settings -> **Volume Rolloff can be set to Linear Rolloff**
* You can then edit the min distance and max distance to your preference.

### **_Useful functions in Audio3D script_**

`// PlaySoundEffect(string audioID)`

`// PlayMusic(string audioID, bool loop)`

`// SetMinDistance(float minDistance) "Distance of sound"`

`// SetMaxDistance(float maxDistance) "Distance of sound"`
