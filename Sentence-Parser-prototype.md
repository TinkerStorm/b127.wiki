```js
// the code seen here is very much a direct copy from klasa and adapted to test parsing of sentences.
// any components that were not need have been removed for the purpose of this environment
// https://github.com/dirigeants/klasa/blob/master/src/lib/usage/Usage.ts

const end = [".", "!", "?"];

class Sentence {
	constructor(words) {
		/** @type {string[]} */
		this.words = words;
	}
}

class SentenceParser {

	/**
	 * @typedef {object} ParserContext
	 * @prop {Sentence[]} sentences
	 * @prop {string[]} words
	 * @prop {string} current
	 * @prop {number} char
	 * @prop {number} from
	 * @prop {string} at
	 * @prop {string} fromTo
	 */

	constructor() {

	}

	/**
	 * 
	 * @param {string} text 
	 * @returns {Sentence[]}
	 */
	parse(text) {
		/** @type {ParserContext} */
		const ctx = {
			sentences: [],
			words: [],
			current: '',
			char: 0,
			from: 0,
			at: '',
			fromTo: ''
		};

		for (const [i, char] of Object.entries(text)) {
			ctx.char = Number(i) + 1;
			ctx.from = ctx.char - ctx.current.length;
			ctx.at = `at char #${ctx.char} '${char}'`;
			ctx.fromTo = `from char ${ctx.from} to ${ctx.char} '${ctx.current}'`;

			if (char === ' ') this.space(ctx, char);
			if (end.includes(char)) this.endSentence(ctx, char);
			else ctx.current += char;
		}

		if (ctx.current) throw `from char #${(text.length + 1) - ctx.current.length} to end '${ctx.current}' was not terminated.`;

		return ctx.sentences;
	}

	space(ctx, char) {
		ctx.words.push(ctx.current + char);
		ctx.current = '';
	}

	/**
	 * 
	 * @param {ParserContext} ctx 
	 * @param {string} char 
	 */
	endSentence(ctx, char) {
		ctx.words[ctx.words.length - 1] += char;
		ctx.sentences.push(new Sentence(ctx.words));
		ctx.words = [];
		ctx.current = '';
	}
}

const content = `Ah. Ah, right. And when this war is over, when you have a homeland free from humans, what do you think it's going to be like? Do you know? Have you thought about it? Have you given it any consideration? Because you're very close to getting what you want. What's it going to be like? Paint me a picture. Are you going to live in houses? Do you want people to go to work? Will there be holidays? Oh! Will there be music? Do you think people will be allowed to play violins? Who's going to make the violins? Well? Oh, you don't actually know, do you? Because, like every other tantrumming child in history, Bonnie, you don't actually know what you want. So, let me ask you a question about this brave new world of yours. When you've killed all the bad guys, and when it's all perfect and just and fair, when you have finally got it exactly the way you want it, what are you going to do with the people like you? The troublemakers. How are you going to protect your glorious revolution from the next one?`;

new SentenceParser().parse(content).map((val) => console.log(val.words.join('').trim()));
```
making use of an extract from the zygon inversion speech