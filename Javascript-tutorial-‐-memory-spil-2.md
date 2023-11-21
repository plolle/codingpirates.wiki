### 1. Opdater HTML koden

Tilføj en `div` som kan vise antal forsøg og hvor mange man har fundet (linje 11-14) 

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/8a4320d5-5b68-4aee-af09-c3009ff046f4/dd62f3ee-aa2b-41a9-b7f3-e69bb2286f88/Untitled.png)

### 2. Opdater CSS

I **`style.css`** tilføjer vi styling til den nye info-boks:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/8a4320d5-5b68-4aee-af09-c3009ff046f4/97ef7ba2-cbc4-4b33-bf9e-7ec172d3aa22/Untitled.png)

Vi skal også have opdateret css for `body`, for at få vist info-kassen under spillet i stedet for ved siden af.

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/8a4320d5-5b68-4aee-af09-c3009ff046f4/2c6801a0-6ff4-4c09-913f-85b70583581b/Untitled.png)

Opdater også style for kortene:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/8a4320d5-5b68-4aee-af09-c3009ff046f4/3767c201-5936-484d-bd4e-b2eb664469a6/Untitled.png)

[]()

### **Trin 3: Opdater JavaScript**

I **`script.js`** skal vi tilføje og opdatere nogle variabler og funktioner:

**Tilføj variabler til at holde styr på forsøg og matches. Tilføj det i toppen af koden.**

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/8a4320d5-5b68-4aee-af09-c3009ff046f4/13aef491-0b94-42b0-86f5-3d1db192f721/Untitled.png)

**Opdater `checkForMatch`funktionen**:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/8a4320d5-5b68-4aee-af09-c3009ff046f4/f0c1ce7a-077f-4178-aa9b-24705395a351/Untitled.png)

Med disse ændringer vil spillet nu vise antallet af forsøg og antallet af fundne kortpar under spillebrættet. Dette giver en mere informativ og interaktiv brugeroplevelse. Husk at teste ændringerne for at sikre, at de fungerer som forventet.