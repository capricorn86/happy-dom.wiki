There is a separate project called [happy-dom-without-node](https://github.com/capricorn86/happy-dom-without-node) that makes it possible to use Happy DOM without Node.js (e.g. in a real browser such as Chrome).

The long term goal is for Happy DOM to support this built into the `happy-dom` package or that cloud vendors and other Javascript runtime environments support enough of the Node.js API to support Happy DOM.

## Installation

```bash
npm install happy-dom-without-node
```

## Usage

```javascript
import { Window } from 'happy-dom-without-node';

const window = new Window({ url: 'https://localhost:8080' });
const document = window.document;

document.body.innerHTML = '<div class="container"></div>';

const container = document.querySelector('.container');
const button = document.createElement('button');

container.appendChild(button);

// Outputs "<div class="container"><button></button></div>"
console.log(document.body.innerHTML);
```
