<img width="272" alt="Screenshot 2022-10-25 at 09 36 43" src="https://user-images.githubusercontent.com/112861555/197713750-851f2c1a-a958-4f01-9c4b-5b322b50b31b.png">


Het maken van het chatbot vond ik heel erg leerzaam en uitdagend. Doordat ik een beginner ben wist ik niet waar ik moest beginnen, Maar gellukig had ik hulp gekregen van mijn docenten en van YouTube!

Ik heb met HTML, CSS en ook met JavaScript geprogrameert. Het was de eerste keer dat ik Javascript had gebruikt. Om eerlijk tezijn ik had geen idee wat ik allemaal had getypt, maar uiteindelijk wist ik wel wat de doel was en na het code te bekijken en mijn docenten vragen te stellen begrijp ik nu veel meer!

Als eerts was ik begonnen met schetsen, breakdownschetjes en figmas maken. (zie ontwerp)
Het eerst waarmee ik begon (in mijn code) was het maken van mijn mappen structuur in Visual Studio Code en de passende benamingen daarbij.
Ik heb hier al een paar videos gekeken en wat ik alvast wist is dat ik twee css en script mapjes moest maken om het wat makkelijker te begrijpen.

<img width="200" alt="Screenshot 2022-10-26 at 11 19 43" src="https://user-images.githubusercontent.com/112861555/197988108-85ace9a2-8a6b-4088-84fa-8f67a7c28728.png"> 

<img width="243" alt="Screenshot 2022-10-26 at 10 58 44" src="https://user-images.githubusercontent.com/112861555/198921091-d1a5972e-4bd9-46d4-b300-b220f04062af.png">


### Static mappen structuur
 
<ul>
  <li>Indext.html</li>
  <li>Chat.css</li>
  <li>Home.css</li>
  <li>Chat.js</li>
  <li>Responses.js</li>
</ul>


Als eerst heb ik mijn CSS en mijn JavaScript gelinkt aan mijn HTML daarna

### HTML

Bij mijn HTML code heb ik de elementen div, div class, div id, span en button gebruikt.
In mijn codes heb ik comments staan boven elke code.

Ik begon eerst met de "chat-bar-collapsible" te maken en een button id te geven en daarnaast een icoontje te plaatsen.
Mijn idee was om mijn chat collapsible te maken zodat het niet de heletijd op jou scherm moet staan, dat lijkt mij storend. Met een collapsible chat kan je de chat clicken en omhoog laten komen als je een vraag hebt. En op mijn chat bar collapsible heb ik de text "Heb je een vraag?" staan zodat het duidelijk is waar je moet clicken.

<img width="1013" alt="Screenshot 2022-10-31 at 03 38 56" src="https://user-images.githubusercontent.com/112861555/198919707-a0d9cbc5-a946-4ada-8ea8-1ff9e0247253.png">

Verder heb ik de "Message Container" gemaakt met een div class en daarin de "Messages". Hier heb ik dus mijn chat-bar-block gemaakt en de start message getypt en daarbij heb ik ook een chat-timestamp (midden in mijn chat staat de tijd) gemaakt.

<img width="1013" alt="Screenshot 2022-10-31 at 03 42 23" src="https://user-images.githubusercontent.com/112861555/198920038-1cb21f36-f445-4d6f-a5a5-6c45af15437b.png">

En als laatst heb ik "chat-bar-icons" geplaatst bij de chat. Rechts onder heb ik twee icoontjes geplaatst namelijk de rode heart icoontje (hartje kan sturen) en een grijze send icoontje (als je hierop click wordt een automatishe message gestuurd). 

<img width="1013" alt="Screenshot 2022-10-31 at 03 46 41" src="https://user-images.githubusercontent.com/112861555/198920492-73b986ff-a32c-446e-b8ff-1a6f17e1b541.png">


<img width="500" alt="Screenshot 2022-10-26 at 11 31 19" src="https://user-images.githubusercontent.com/112861555/197990866-9b43109d-6db1-45ba-be48-70a7d09297bb.png">

<img width="500" alt="Screenshot 2022-10-26 at 11 31 37" src="https://user-images.githubusercontent.com/112861555/197990905-78c1097e-b240-488a-9481-864d4c49bd75.png">


### CSS

Ik heb CSS gebruikt om de chatbox te stijlen en wat leuker te maken. Ik heb verschillende elementen (Propertys) gebruikt. Ook heeft CSS geholpen om Javascript te ondersteunen. Bij mijn CSS heb ik een chat.css en een home.css gemaakt. 
Bij het Home.css heb ik de font family en de background color geplaatst en de rest saat bij het Chat.css.


<img width="1013" alt="Screenshot 2022-10-31 at 04 08 09" src="https://user-images.githubusercontent.com/112861555/198922898-b1394ae0-ff9c-4b6a-a1a6-4a395b8f79e8.png">

Verder heb ik alle text de correcte groote, kleur, positie en stijl gegeven (Propertys). Ik heb de chat responsive gemaakt en ook heb ik een float up effect op de messages geplaatst. Ook heb ik mijn chat rechts beneden geplaatst (collapsible).


<img width="500" alt="Screenshot 2022-10-31 at 04 12 48" src="https://user-images.githubusercontent.com/112861555/198923533-aea1244b-6b28-408f-b445-5c89bdca18c6.png">

<img width="570" alt="Screenshot 2022-10-31 at 04 13 41" src="https://user-images.githubusercontent.com/112861555/198923580-a694cf4c-e336-4fed-b3e1-857f2a12b315.png">


### Javascript

Dit is waar ik denk "The magic happens". 
Hier heb ik ervoor gezorgt dat de collapsible werkt als je erop clickt (var coll = document.getElementsByClassName("collapsible")) daarna heb ik "function getTime" geplaatst hier heb ik ingesteld dat als de tijd (nummer) minder is dan 10 krijgt het een 0 voor het nummer bijvoorbeeld het is negen uur komt het niet 9:00 te staan maar 09:00 en als het boven de 10 is hoef dat niet bij uur en min! (let time = hours + ":" + minutes;)

<img width="800" alt="Screenshot 2022-10-31 at 04 31 09" src="https://user-images.githubusercontent.com/112861555/198925598-62286b52-8183-47de-9be9-e867f38c4001.png">

Verder heb ik first message (automatische message) en de response gemaakt.

<img width="800" alt="Screenshot 2022-10-31 at 04 31 34" src="https://user-images.githubusercontent.com/112861555/198926377-44cbb88f-69d0-4ea7-8def-68411c5dfe60.png">

Bij Javascript heb ik ook twee gemaakt namelijk chat.js en responses.js, Net liet ik de chat.js zien en wat ik daar heb allemaal getypt. Bij het responses.js heb ik bepaalde worden of zinnetjes ingesteld met passende antwoorden. (simple responses)

<img width="800" alt="Screenshot 2022-10-31 at 04 42 56" src="https://user-images.githubusercontent.com/112861555/198926939-a84d5e51-8bf8-4e03-9861-98bec29e8cb4.png">




