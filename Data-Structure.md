# Data structure

The game scenario is all contained inside a data structure that resides `in data/data.js` file.

Example beginning data.js
```javascript=
export default {
  places: [
    {
      id: 0,
      text: "Playground",
      icon: "/img/places_icons/Playground_icon.svg",
      requiredStars: 0,
      image: "/places_backgrounds/Playground.png",
      width: "200px",
      coordinates: [42, 70],
      interactions: [
        {
          id: 1,
          text: "Kids on the swing",
          question: [
            "Can you tell what Leonie and Reuben are feeling?",
            "Select all the matching words"
          ],
          image: "/img/interactions/Slide_happy",
          coordinates: [20, 66],
          width: "225px",
          radius: 12,
          requiredStars: 0,
          answers: [
            {
              id: 2,
              text: "Happy",
              correct: true,
              response: "Correct! They look like they are happy"
            },
            {
              id: 3,
              text: "Sad",
              correct: false,
              response: "Look again! Do they look like they are sad?"
            }
          ],
          hints: [
            {
              id: 10,
              text: "Look at their faces, are they smiling?",
              answers: [2, 3]
            },
          ]
        }...
```
Every element that has an id, needs a number that is unique throughout the whole data object.

It is an object{} with `places` as an array[] of place objects{}.
### Each place object has:
- id: 0 --
- text: "Playground" // name of the place
- icon: "/img/places_icons/Playground_icon.svg" // file that has an icon for the place on the map
- requiredStars: 0,   // how many interactions completed are needed to unlock that place
- image: "/places_backgrounds/Playground.png", // image that is displayed as a background for list of interactions
- width: "200px", // width of the icon
- coordinates: [42, 70], // percentage from the right, percentage from top on the screen
- interactions:[] // list of insteractions in that place

### Each intaractions is an object{} with following properties:
- id: 1,
- text: "Kids on the swing",
- question: [
  "Can you tell what Leonie and Reuben are feeling?",
  "Select all the matching words"
],
- image: "/img/interactions/Slide_happy", // icon for the interaction will be with .svg extention and .png for interaction screen
- coordinates: [20, 66], // percentage from the right, percentage from top on the screen
- width: "225px", // width of the icon 
- requiredStars: 0, // how many interactions withing the place that interaction needs to unlocked
- answers: [] // list of answer objects
- hints: []  // list of hints objects

### Each answer has properties:
- id: 2
- text: "Happy", // text displayed on the button 
- correct: true, // is this a correct answer?
- response: "Correct! They look like they are happy" // what to display when pressed

### Each hint has properties:    
- id: 10
- text: "Look at their faces, are they smiling?", // text displayed as a hint
- answers: [2, 3]  // this hint refers to answers with ids 2 and 3         
                    