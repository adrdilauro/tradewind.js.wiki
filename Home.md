### Introduction

<b>Tradewind.js</b> provides only one command, `run`. To this command you should pass an array of instructions.

Each `instruction` (element of the array of instructions) represent an animation.

### How to write a single tradewind.js instruction

This is the most basic instruction:

```javascript
{
  elements: "[DOM selector of elements]",
  animations: [
    {
      property: "property1",
      animationDetails: {
        duration: "1s",
        delay: "0.5s",
        easing: "linear"
      }
    }
  ]
}
```