16.07 mercoledì 11 ottobre 2017

- Lag nel Networking in generale 
- * Aumentare le soglie per il movimento degli oggetti, mani e testa?
- Ocean Water not for VR :-( 
- Calore del fuoco not for VR (Disabilita calore)
- Teleport in aree ed oggetti proibiti da mettere e controllare (inserire exclude teleport...??)
- Grab cubo non fuzionante
- Specchio e vetro delle ampolle not for VR.
- Audio Bineurale comunque da ricontrollare.

1. Problema Teleport. Ho provato ad inserire un semplice script "ExcludeTeleport" così come indicato nei tutorial:

![Schermata 2017-10-12 alle 16.39.02.png](https://bitbucket.org/repo/647946A/images/3207201860-Schermata%202017-10-12%20alle%2016.39.02.png)
![Schermata 2017-10-12 alle 16.39.11.png](https://bitbucket.org/repo/647946A/images/545321156-Schermata%202017-10-12%20alle%2016.39.11.png)
![Schermata 2017-10-12 alle 16.46.48.png](https://bitbucket.org/repo/647946A/images/4090290665-Schermata%202017-10-12%20alle%2016.46.48.png)

Il tutto però non sembra funzionare continuo ad entrarci dentro :-(

**Soluzione: 
Convertire ed utilizzare box collider. Attenzione quando ProBuild cambia i Collider annulla tutti gli script collegati! Convertire in box collider e poi aggiunger script ExcludeScript.****

![Schermata 2017-10-12 alle 17.20.11.png](https://bitbucket.org/repo/647946A/images/2804398760-Schermata%202017-10-12%20alle%2017.20.11.png)

Ma non è ancora perfetto bisogna allontanarsi dai bordi o trovare il modo.

```
#!txt

Attuale versione VRTK:
Versions
  Unity: 2017.1.1f1 (5d30cf096e79)
  VRTK: 3.2.1 (may not be correct if source is GitHub)
  SteamVR: 1.2.2
  OVRPlugin (Oculus Utilities)
    wrapperVersion: 1.15.0
    version: 0.0.0
    nativeSDKVersion: 0.0.0
VR Settings
  Standalone: None, Oculus, OpenVR
Scripting Define Symbols
  Standalone: CROSS_PLATFORM_INPUT;VRTK_DEFINE_OCULUS_UTILITIES_1_12_0_OR_NEWER;VRTK_DEFINE_SDK_OCULUS;VRTK_DEFINE_SDK_STEAMVR;VRTK_DEFINE_STEAMVR_PLUGIN_1_2_1_OR_NEWER;VRTK_DEFINE_STEAMVR_PLUGIN_1_2_2_OR_NEWER
  iOS: CROSS_PLATFORM_INPUT
  iOS: CROSS_PLATFORM_INPUT
  Android: CROSS_PLATFORM_INPUT;VRTK_DEFINE_OCULUS_UTILITIES_1_12_0_OR_NEWER;VRTK_DEFINE_SDK_OCULUS
```