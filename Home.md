## 1 - Introduction

<b>Tradewind.js</b> provides only one command, `run`. To this command you should pass an array of instructions.

Each `instruction` (element of the array of instructions) represent an animation.

## 2 - How to write a single tradewind.js instruction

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
      },
      final: "[final value of the animation]"
    }
  ]
}
```

- In <b>elements</b> you need to put a simple DOM selector, like the ones used in jQuery. If for instance you want to apply the same animation to all the elements with class "red", you should set `elements: ".red"`.
- In <b>animations</b> you need to write an array of properties. Each element of this array must specify:
  - <b>property</b>, the property that you want to animate using CSS3 transitions, let's say "width": you'll write `property: "width"`
  - <b>animationDetails</b> duration, delay, easing (see the CSS3 specifications for these; in the CSS3 syntax `easing` corresponds to `timing-function`)
  - <b>final</b> the final value that you want the property to assume

Let's make an example: I want the div with selector `#ball` to change smoothly color to red, with a duration of 1 second. The call to <b>tradewind.js</b> will be:

```javascript
tradeWind.run([
  {
    elements: "#ball",
    animations: [
      {
        property: "background-color",
        animationDetails: {
          duration: "1s",
          delay: "0s",
          easing: "linear"
        },
        final: "red"
      }
    ]
  }
]);
```

In this basic call, you are passing an array containing only one instruction. This instruction applies to the elements matched by the selector "#ball" (thus, only one because it's a HTML id); the property to be animated is only one, "background-color"; the final value is "red".

## 3 - Callbacks

You can pass a callback as the second parametern of `run`. The callback will be executed when the last of the animatable properties has finished its transition.

```javascript
tradeWind.run(instructions); // no callback
tradeWind.run(instructions, function () {
  // here goes the callback
});
```
Callbacks are cross browser. Tradewind innerly calculates the overall timing, and uses `setTimeout` to ensure that the callback is fired only once, in the exact end of the animations.

## 4 - How tradewind.js parses your instructions into CSS3 transitions

The following <b>tradewind.js</b> call

```javascript
tradeWind.run([
  {
    elements: "#ball, #cube",
    animations: [
      {
        property: "background-color",
        animationDetails: {
          duration: "1s",
          delay: "0s",
          easing: "linear"
        },
        final: "red"
      }
    ]
  }
]);
```
gets parsed into

```css
#ball {
  -webkit-transition-property: "background-color";
  -moz-transition-property: "background-color";
  -o-transition-property: "background-color"; 
  transition-property: "background-color";
  -webkit-transition-duration: "1s";
  -moz-transition-duration: "1s";
  -o-transition-duration: "1s";
  transition-duration: "1s";
  -webkit-transition-timing-function: "linear";
  -moz-transition-timing-function: "linear";
  -o-transition-timing-function: "linear";
  transition-timing-function: "linear";
  -webkit-transition-delay: "0s";
  -moz-transition-delay: "0s";
  -o-transition-delay: "0s";
  transition-delay: "0s";
  background-color: "red";
}

#cube {
  -webkit-transition-property: "background-color";
  -moz-transition-property: "background-color";
  -o-transition-property: "background-color"; 
  transition-property: "background-color";
  -webkit-transition-duration: "1s";
  -moz-transition-duration: "1s";
  -o-transition-duration: "1s";
  transition-duration: "1s";
  -webkit-transition-timing-function: "linear";
  -moz-transition-timing-function: "linear";
  -o-transition-timing-function: "linear";
  transition-timing-function: "linear";
  -webkit-transition-delay: "0s";
  -moz-transition-delay: "0s";
  -o-transition-delay: "0s";
  transition-delay: "0s";
  background-color: "red";
}
```

As you can see, you save a lot of lines of code, and the overall animation is much more readable. 

Moreover, all these styles are applied inline and completely removed after the animation is over. If you want to animate an object just once, why defining a permanent CSS style on it?

## 5 - Default values

The three fields of `animationDetails` are not compulsory. When not specified, each of those field will be compiled into its default value:
```javascript
{
  duration: "0s",
  delay: "0s",
  easing: "ease"
}
```

If you want you can use the three default values together, by just not defining `animationDetails`.

For example, the following are all valid declarations of animations:
```javascript
{
  property: "width",
  animationDetails: {
    delay: "1.4s"
  }
  final: "30px"
};

{
  property: "width",
  animationDetails: {
    duration: "1s",
    easing: "linear"
  }
  final: "30px"
};

{
  property: "width",
  final: "30px"
};
```

## 6 - Prestyles

[si usano per cose che vanno chiuse resettate e riaperte]
[anche si usano per cose che devono apparire all'improvviso]

## 7 - IE8 and IE9

[esempio di doppia callback, doppia animazione, rischio]
[attenzione ad opacità, prestili]

## 8 - Compatibility with existing CSS3 transitions

## 9 - Real life examples

[metti links di esempi, pacchetti zip]