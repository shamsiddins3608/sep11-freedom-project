# Tool Learning Log

## Tool: **[Math.js](https://mathjs.org/)**

## Project: **Math Learning Game**

### 10/24/26:

#### Learning Log #1

- What is Math.js? Well its an open source library that supports big numbers, complex numbers, fractions, units, strings, arrays, matrices, and does symbolic compuation. While Javascripts built in math library is limited to only basic math, Math.js extends these limitation.
- To install Math.js you have to download it using `npm install mathjs`
- When installing math.js I saw many folders with files pop up in my repository. They contained `seedrandom`, `complex.js`, `decimal.js`, and more. When trying to use it on the website, and make a working calculator I had many troubles, I didnt know how to set it up. So I read the math.js docs, and after many tries I made a working prototype.

```html
<input id="input" value="" oninput="out.value = eval(value)" />

<h1><output id="out">Welcome to my Calculator</output></h1>
```

It creates a text box where the user types their calculations, and the `oninput=""` instantly executes that and outputs it in the `<output>`. Inside the `oninput`, `value` grabs the user input, `out.value` takes the answer, and pushes it in `<output>` to display it. <br>

Calculator example:
<br>

![Prototype website](../assets/image.png)

- Websites used: [Download](https://mathjs.org/download.html), [Documentation](https://mathjs.org/docs/index.html), [Examples](https://mathjs.org/examples/index.html).

### 11/8/26:

#### Learning Log #2

- Today I fixed my code for the calculator to work correctly, make exponents, parantheses multupication work.
- After tinkering with my tool for a long time, I have found two bugs, the exponents - ^, and multiplication - () didn't work because Javascript didn't recognize them. In order to solve this, I used the .replace method which changes certain characters in the equation, for example it turns 3(5) into 3\*(5), and 3^3 turns into 3\*\*3 so that Javascript can correctly calculate it. <br>
  Code:

```js
<input id="input" oninput="out.value = eval(value.replace(/(\d)\(/g, '$1*(').replace(/\^/g, '**'))">
```

- Now my basic calculator works correctly, and can intake, and output large amount of values.<br>

Calculator example:
<br>
![Fixed Calculator](../assets/large-value.png)

- Sources used: [Mozilla](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace).

### 11/22/26:

#### Learning Log #3

- Today I tried to use KaTeX which is a fast math typesetting library that will turn raw math 3^5sqrt6 into beautiful formatted math. The first thing I did was try out different math symbols such as exponents, and square roots. They worked great, and looked good.<br>

KaTeX preview:
<br>
![KaTeX preview](../assets/KaTeX.png)

- I began implementing KaTeX with Math js together using the [KaTeX docs](https://katex.org/docs/node) to download it, and I actually made a good beautiful prototype of the website that functions with math js, and calculates stuff.

Website:

![Website with Katex](../assets/Website_with_Katex.png)

Code:
```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="./node_modules/katex/dist/katex.min.css">
  <script src="./node_modules/katex/dist/katex.min.js"></script>
  <script src="./node_modules/mathjs/lib/browser/math.js"></script>
</head>
<body>

  <input id="input" placeholder="Try: 3^5 + 6">
  <h2 id="pretty"></h2>
  <h1><output id="out">Welcome to my Calculator</output></h1>

  <script>
    const input = document.getElementById('input');
    const pretty = document.getElementById('pretty');
    const out = document.getElementById('out');

    input.oninput = () => {
      try {
        katex.render(math.parse(input.value).toTex(), pretty);
        out.value = math.evaluate(input.value);
      } catch (e) {}
    };
  </script>

</body>
</html>
```
Steps:

1) The code loads the libraries of Math js, and KaTeX.
2) Creates a text box where the user can type their math equation.
3) Creates a text area where KaTeX outputs the beautiful formatted math equation. 
4) Creates a out area where the equation gets solved using Math js and outputs the solution, and waits till the User inputs a complete equation rather than outputting lots of errors into the console.

- Sources used: [KaTeX](https://katex.org/), [KaTeX Docs](https://katex.org/docs/node), [Math.js Docs](https://mathjs.org/docs/index.html), [Mozilla](https://developer.mozilla.org/en-US/docs/Web/API/Document/getElementById). 

### 11/29/26

#### Learning Log #4
- Today I started messing around with how to turn my basic calculator that uses `Math.js` and `KaTeX` and turn it into an actual math game.
- First, I tried to picture out the layout of the website by looking at how my current HTML elements (`#input`, `#pretty`, and `#out`) are on the page.
- Right now, the website just takes whatever the user types, uses `math.parse().toTex()` and `katex.render()` to make it look like a real math notation in the `<h2>`, and then uses `math.evaluate()` to output out the answer in the `<output>` tag.
- I realized that to make this an actual game instead of just a calculator, I have to flip the whole logic backwards. Instead of solving whatever the user types in, the website needs to make its own math problems, output it  with `KaTeX`, and use `Math.js` in the backend to check if the user's answer is matches to the correct one.
- Next time, I’m going to figure out how to make random math equations in JavaScript using a package from github, display them with KaTeX, and check the user's answer against `math.evaluate()`.

### 12/6/26

#### Learning Log #5

- Today I began my learning by downloading the random math equation generator called [RandMatQuGeA](https://github.com/richie-rich90454/RandMatQuGeA) which is a free open source random math equation generator that covers 204 topics from arithmetic to linear algebra, it checks every answer instantly, and runs as a web app, It generates its own questions rather than asking a language model for them, so a wrong answer is never the app's fault and the same question never changes between runs.

- What interested me about this project was that it uses Math.js, KaTeX, and MathJax. Since I have already experimented with Math.js and KaTeX, I wanted to see how these tools could work together to generate random math questions, display them, and check the user's answers.

- Using the Random Math Question Generator, I plan to make a section in the website where the User can practice random math questions based on any topic. What I like about it is that it visualizes graphs, which opens many doors for my project because it is possible to include many more topics such as trigonometry.

#### Example:
![Rand](../assets/Rand.png)

### 12/13/26

#### Learning Log #6

- Today I began by using the Random Math Question Generator, and wrote some code that will generate basic multiplication. Its a function that generates two random numbers ranging from 1-10, and combines them into a math expression, and then calculates it, and stores the correct answer. Katext displays the formatted question, and then compares the User's answer with it.
```js
function checkAnswer(){
        let userAnswer = document.getElementById("answer").value;

        if(userAnswer === ""){
            return;
        }

        if(Number(userAnswer) === correctAnswer){
            document.getElementById("result").textContent = "Correct!";
        } else {
            document.getElementById("result").textContent = "Incorrect!";
        }
    }

    generateQuestion();
```
Question Example:
![Practice Question](../assets/Practice.png)

  <!--
- Links you used today (websites, videos, etc)
- Things you tried, progress you made, etc
- Challenges, a-ha moments, etc
- Questions you still have
- What you're going to try next
  -->
