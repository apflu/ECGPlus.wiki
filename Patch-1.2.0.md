## rhythm above fib 50 adjustments
It was more or less too periodic and same as a sin wave. Patch 1.2.0 will adjust it with different amplitude, and T wave et.al. will change accrodingly. 

Also, HR(heart rate) and PR (Pulse rate) are now separated to show a better graph.

PR is (nearly) the effective heart rate for limbs, and it represents the vanilla heart rate. 

## Atrioventricular dissociation and capture beat
<img width="1335" height="493" alt="image" src="https://github.com/user-attachments/assets/c85d04dc-df3f-4a60-92a5-962910dbf5b0" />

P wave in VT may have some interesting behaviour in extreme circumstances, for example before a deadly Vfib appear. A capture beat is a "lucky" P wave that triggers a whole sin rhythm.

## manual defib

manual defibrillator also changed accrodingly and will blink if \deltaHR and \deltaPR > 10%. 

Auto marking now requires int 8 to switch on.

Added the missing coord shader.

## other qol

Annotations will now much less likely to overlap.