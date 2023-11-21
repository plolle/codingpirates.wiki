### 1. Opdater HTML koden

Tilføj en `div` som kan vise antal forsøg og hvor mange man har fundet (linje 11-14) 

![image](https://github.com/plolle/codingpirates/assets/121482571/257257ac-5e7f-4a35-a5e5-5a9534f1fd4e)


### 2. Opdater CSS

I **`style.css`** tilføjer vi styling til den nye info-boks:

![image](https://github.com/plolle/codingpirates/assets/121482571/c46b5153-dea2-4358-b600-2579dd4a7476)


Vi skal også have opdateret css for `body`, for at få vist info-kassen under spillet i stedet for ved siden af.

![image](https://github.com/plolle/codingpirates/assets/121482571/3fa600c6-368a-42b7-96e8-85a88e163575)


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