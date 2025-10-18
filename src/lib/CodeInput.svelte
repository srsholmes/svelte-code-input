<script lang="ts">
	import { run } from 'svelte/legacy';

	import { onMount } from 'svelte';
	import type { Props } from './types.js';
	import { handleEnterKey, handleTabKey } from './utils.js';

	interface Props_1 {
		prismJS?: Props['prismJS'] | null;
		highlightjs?: Props['highlightjs'] | null;
		value: Props['value'];
		language: Props['language'];
		onChange: Props['onChange'];
		placeholder: Props['placeholder'];
		resize: Props['resize'];
		autoHeight?: boolean;
	}

	let {
		prismJS = null,
		highlightjs = null,
		value,
		language,
		onChange,
		placeholder,
		resize,
		autoHeight = true
	}: Props_1 = $props();

	let preElement: HTMLPreElement = $state();
	let textAreaElement: HTMLTextAreaElement = $state();
	let wrapperElement: HTMLDivElement = $state();
	let outerElement: HTMLDivElement = $state();

	// Used to detect when the user manually resizes the wrapper with handle
	let wrapperHeight: number;
	let wrapperWidth: number;

	let manualResize = false;
	let mounted = $state(false);
	let codeTokens = $state('');

	onMount(async () => {
		watchResize();
		if (autoHeight) {
			setAutoHeight();
		}
		setBackgroundWrapper();

		mounted = true;
	});

	function setBackgroundWrapper() {
		const preBackground = window.getComputedStyle(preElement).backgroundColor;
		outerElement.style.backgroundColor = preBackground;
	}

	function setSizes() {
		const { height, width } = getTextareaSize();
		preElement.style.width = `${width}px`;
		preElement.style.height = `${height}px`;
		wrapperElement.style.width = `${width}px`;
		wrapperElement.style.height = `${height}px`;
		const rem = parseFloat(window.getComputedStyle(document.documentElement).fontSize);

		outerElement.style.width = `${width + rem}px`;
		outerElement.style.height = `${height + rem}px`;
	}

	function getTextareaSize() {
		const { height, width } = textAreaElement.getBoundingClientRect();
		return { height, width };
	}

	function setAutoHeight() {
		if (manualResize === true) {
			return;
		}
		wrapperElement.style.height = `0px`;
		wrapperElement.style.height = textAreaElement.scrollHeight + 'px';
	}

	function watchResize() {
		new ResizeObserver(setSizes).observe(textAreaElement);
	}

	function syncScroll() {
		preElement.scrollTop = textAreaElement.scrollTop;
		preElement.scrollLeft = textAreaElement.scrollLeft;
		// Prevents a scrolling issue when the user manually resizes the wrapper
		if (textAreaElement.scrollTop > preElement.scrollTop) {
			textAreaElement.scrollTop = preElement.scrollTop;
		}
		if (textAreaElement.scrollLeft > preElement.scrollLeft) {
			textAreaElement.scrollLeft = preElement.scrollLeft;
		}
	}

	function handleKeyDown(event: KeyboardEvent) {
		let input_element = textAreaElement;
		let code = input_element.value;
		if (event.key === 'Tab') {
			handleTabKey(event, input_element, code);
			onChange(input_element.value);
		}
		if (event.key === 'Enter') {
			handleEnterKey(event, input_element);
			onChange(input_element.value);
		}
	}

	async function handleInput(e: Event) {
		// console.log('handleInput', e.target.value);
		onChange((e.target as HTMLTextAreaElement).value);
	}

	function handleMouseDown() {
		const { height, width } = getTextareaSize();
		wrapperHeight = height;
		wrapperWidth = width;
	}

	function handleMouseUp() {
		const { height, width } = getTextareaSize();
		if (height !== wrapperHeight || width !== wrapperWidth) {
			manualResize = true;
		}
	}

	run(() => {
		if (mounted === true) {
			try {
				if (prismJS != null) {
					if (prismJS.languages[language]) {
						if (autoHeight) {
							setAutoHeight();
						}
						const tokens = prismJS.highlight(value, prismJS.languages[language], language);
						codeTokens = tokens;
					} else {
						if (autoHeight) {
							setAutoHeight();
						}
						codeTokens = prismJS.util.encode(value).toString();
					}
				} else if (highlightjs != null) {
					const tokens = highlightjs.highlight(value, {
						language: language
					}).value;
					if (autoHeight) {
						setAutoHeight();
					}
					codeTokens = tokens;
				}
			} catch (e) {
				console.error(e);
			}
		}
	});
</script>

<div bind:this={outerElement} style={`padding: 1rem; box-sizing: border-box;`} class="outer-wrapper">
	<div
		onmousedown={handleMouseDown}
		onmouseup={handleMouseUp}
		bind:this={wrapperElement}
		class={'wrap'}
	>
		<textarea
			class={`${resize ? [`resize-${resize}`] : ''}`}
			spellcheck={false}
			onkeydown={handleKeyDown}
			oninput={handleInput}
			onscroll={syncScroll}
			bind:this={textAreaElement}
			placeholder={placeholder || 'Type code here...'}
			{value}
		></textarea>
		<!-- Keep this as a single line to preserve whitespace -->
		<pre bind:this={preElement} class={`language-${language}`} aria-hidden={true}><div
				class="code-highlighted">{@html codeTokens}</div></pre>
	</div>
</div>

<style>
	/* Original CSS written by Oliver Geer (WebCoder49) */
	/* https://css-tricks.com/creating-an-editable-textarea-that-supports-syntax-highlighted-code/ */
	/* Updated for svelte-code-input */

	.outer-wrapper * {
		box-sizing: border-box;
	}

	.wrap {
		position: relative;
		display: block;
		min-height: 60px;
		box-sizing: border-box;
		position: relative;
		top: 0;
		left: 0;
		display: block;
		overflow: hidden;
		min-height: 76px;
		font-size: 16px;
		font-family: monospace;
		line-height: normal;
		tab-size: 2;
		caret-color: darkgrey;
		white-space: pre;
	}

	.wrap textarea,
	.wrap pre {
		width: 100%;
		height: 100%;
		border: none;
		overflow: auto;
		outline: none;
		position: absolute;
		top: 0;
		left: 0;
		font-family: monospace;
		font-size: inherit !important;
		line-height: inherit !important;
		/* background: transparent; */
		padding: 0 !important;
		margin: 0 !important;
	}

	.wrap textarea,
	.wrap pre,
	.wrap pre * {
		font-size: inherit !important;
		font-family: inherit !important;
		line-height: inherit !important;
		tab-size: inherit !important;
	}

	.wrap textarea {
		display: block;
		color: transparent;
		background: transparent;
		caret-color: inherit !important;
		z-index: 1;
	}

	.wrap pre::-webkit-scrollbar {
		width: 0;
		height: 0;
	}

	.wrap pre {
		z-index: 0;
	}

	.wrap textarea,
	.wrap pre {
		overflow: auto !important;
		white-space: inherit;
		word-spacing: normal;
		word-break: normal;
		word-wrap: normal;
	}

	.wrap textarea.resize-both {
		resize: both;
	}

	.wrap textarea.resize-none {
		resize: none;
	}

	.wrap textarea.resize-horizontal {
		resize: horizontal;
	}

	.wrap textarea.resize-vertical {
		resize: vertical;
	}
</style>
