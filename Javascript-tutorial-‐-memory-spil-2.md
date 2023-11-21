### 1. Opdater HTML koden

Tilføj en `div` som kan vise antal forsøg og hvor mange man har fundet (linje 11-14) 

![image](https://github.com/plolle/codingpirates/assets/121482571/257257ac-5e7f-4a35-a5e5-5a9534f1fd4e)


### 2. Opdater CSS

I **`style.css`** tilføjer vi styling til den nye info-boks:

![image](https://github.com/plolle/codingpirates/assets/121482571/c46b5153-dea2-4358-b600-2579dd4a7476)


Vi skal også have opdateret css for `body`, for at få vist info-kassen under spillet i stedet for ved siden af.

![image](https://github.com/plolle/codingpirates/assets/121482571/3fa600c6-368a-42b7-96e8-85a88e163575)


Opdater også style for kortene:

![image](https://github.com/plolle/codingpirates/assets/121482571/b1b54726-7597-4481-a8a3-9548fac05ebf)



### **Trin 3: Opdater JavaScript**

I **`script.js`** skal vi tilføje og opdatere nogle variabler og funktioner:

**Skift din array med cards ud med en række emojis**

![image](https://github.com/plolle/codingpirates/assets/121482571/31a0910a-679b-48d8-a776-94cffc746e1d)


**Tilføj variabler til at holde styr på forsøg og matches. Tilføj det i toppen af koden.**

![image](https://github.com/plolle/codingpirates/assets/121482571/84834c22-63f5-4a08-9192-8c67abb42dae)



**Opdater `checkForMatch`funktionen**:

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/8a4320d5-5b68-4aee-af09-c3009ff046f4/f0c1ce7a-077f-4178-aa9b-24705395a351/Untitled.png)

Med disse ændringer vil spillet nu vise antallet af forsøg og antallet af fundne kortpar under spillebrættet. Dette giver en mere informativ og interaktiv brugeroplevelse. Husk at teste ændringerne for at sikre, at de fungerer som forventet.