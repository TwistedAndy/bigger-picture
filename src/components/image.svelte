<script>
	import { addAttributes, getThumbBackground, isGalleryKey } from '../utils';

	import Loading from './loading.svelte';

	export let props;
	export let smallScreen;
	export let containerWidth;
	export let containerHeight;
	export let activeDimensions;

	// True while the gallery runs its outro
	export let closing;

	const { activeItem, opts, prev, next } = props;

	const maxZoom = activeItem.maxZoom || opts.maxZoom || 10;

	// The largest zoomed width, the sizes attribute is at least the shown width
	let sizes = 0;

	// Tracks load state of image, shown is true once the img is decoded, then the thumbnail under it goes, so it can't
	// show through a transparent image
	let loaded, showLoader, shown;
	const show = () => (shown = true);

	// Stores pinch info if multiple touch events active
	let pinchDetails;

	// Image html element (.bp-img)
	let bpImg;

	// Track distance for pinch events. Not zero during a pinch, which scales the image with no transition, as a drag moves it
	let prevDiff = 0;

	let pointerDown, hasDragged;

	// The item that a drag to a side shows next to the image: the item, its size and the step to it
	let peek;

	// The pointerdown event and the translate of the image at the start of the drag
	let dragStart, dragStartTranslate;

	// Zero until the size is known, so a zoom before the load does nothing
	let naturalWidth = activeItem.width || 0;

	// Store positions for drag inertia
	const dragPositions = [];

	// Cache pointer events to handle pinch
	const pointerCache = new Map();

	// Zoom level of the image, 1 is the starting size, a CSS transition animates it
	let scale = 1;

	// Translate of the zoomed image, animated with the scale
	let translate = [0, 0];

	// Fit the zoom to a new stage size. Small screens keep the zoom, e.g. on a turn of the phone, and only bring the image
	// back into its bounds. A function, so the statement doesn't run again on each translate change. Before the zoomed
	// statement below, which must see the scale this sets
	const fitZoom = () => {
		if (opts.inline || !smallScreen) {
			reset();
		} else {
			translate = boundTranslateValues(translate);
		}
	};

	// Back to the starting size, in the center
	const reset = () => {
		scale = 1;
		translate = [0, 0];
	};

	$: activeDimensions, fitZoom();

	// True if the image is zoomed past its starting size, the gallery gets it too
	$: zoomed = activeDimensions[0] * (scale - 1) > 10;
	$: props.setZoomed(zoomed);

	// On close, bring a zoomed or dragged image back for the zoom into the thumbnail. The bp-close class of the wrap
	// changes its contain value then, to avoid cropping
	$: if (closing && opts.zoom) {
		reset();
	}

	// A value between -max and max, or 0 when the image is smaller than the stage on that axis
	const clamp = (value, max) => (max < 0 ? 0 : Math.max(-max, Math.min(value, max)));

	// Calculate translate position with bounds
	const boundTranslateValues = ([x, y], newScale = scale) => {
		const maxX = (activeDimensions[0] * newScale - containerWidth) / 2,
			edge = clamp(x, maxX);
		// On a small screen, a drag goes a little past the edge, and more than 20px past it goes to the previous or the next
		// item. Setting pointerDown to undefined stops pointermove from running again
		if (smallScreen && maxX >= 0 && x !== edge) {
			x = pointerDown ? edge + (x - edge) / 10 : edge;
			if (Math.abs(x - edge) > 20) {
				pointerDown = swipe(x - edge);
				x = edge;
			}
		} else {
			x = edge;
		}
		return [x, clamp(y, (activeDimensions[1] * newScale - containerHeight) / 2)];
	};

	// Change the item after a swipe by x. The offset includes the motion of the slide, so the slides move on from where
	// the image shows
	const swipe = (x) => {
		props.setSwipe(x + new DOMMatrix(getComputedStyle(bpImg.closest('.bp-slide')).transform).m41);
		(x > 0 ? prev : next)();
	};

	// Updates zoom level in or out based on amt value
	function changeZoom(amt = maxZoom, e) {
		if (closing) {
			return;
		}

		let newScale = scale + scale * amt;

		if (amt > 0) {
			// Not larger than the max zoom and the natural size, and never smaller, an image that fills
			// the screen past its natural size stays at its scale
			newScale = Math.max(scale, Math.min(newScale, maxZoom, naturalWidth / activeDimensions[0]));
		} else if (newScale < 1) {
			// If requesting image smaller than starting size
			return reset();
		}

		let x = 0,
			y = 0;

		if (e) {
			// Distance clicked from center of image
			const { left, top, width, height } = bpImg.parentNode.getBoundingClientRect();
			x = e.clientX - left - width / 2 - translate[0];
			y = e.clientY - top - height / 2 - translate[1];
		}

		// Keep the clicked point in place
		const ratio = 1 - newScale / scale;

		// Update sizes property, the browser loads a larger source if there is one
		sizes = Math.round(Math.max(sizes, activeDimensions[0] * newScale));
		translate = boundTranslateValues([translate[0] + x * ratio, translate[1] + y * ratio], newScale);
		scale = newScale;
	}

	// Allow zoom to be read / set externally
	Object.defineProperty(activeItem, 'zoom', {
		configurable: true,
		get: () => zoomed,
		set: (bool) => changeZoom(bool ? maxZoom : -maxZoom),
	})

	// Zoom with + and -, and pan the zoomed image with the arrows, the gallery handles the other keys
	const onKeydown = (e) => {
		// Zoom out by the same factor, 1.5x in and 1 / 1.5x out
		const zoom = { '+': 0.5, '=': 0.5, '-': -1 / 3 }[e.key];
		const pan = { ArrowLeft: [100, 0], ArrowRight: [-100, 0], ArrowUp: [0, 100], ArrowDown: [0, -100] }[e.key];
		if (opts.inline || closing || !isGalleryKey(e, opts, props.container)) {
			return;
		}
		if (zoom) {
			changeZoom(zoom);
		} else if (pan && zoomed) {
			e.preventDefault();
			// Starts from the target, so held keys keep panning while the transition runs
			translate = boundTranslateValues([translate[0] + pan[0], translate[1] + pan[1]]);
		} else {
			return;
		}
		e.stopPropagation();
	};

	// The wheel scrolls the page past an inline image that is not zoomed. A wheel listener makes the browser wait for it
	// before it scrolls, so there is none then
	$: if (bpImg) bpImg.parentNode.onwheel = zoomed || !opts.inline ? onWheel : null;

	const onWheel = (e) => {
		// Zoom instead of scrolling the page
		e.preventDefault();
		changeZoom(e.deltaY / -300, e);
	};

	// On drag start, store initial position and image translate values
	const onPointerDown = (e) => {
		// Don't run if right click
		if (e.button !== 2) {
			e.preventDefault();
			if (e.isPrimary) {
				// A new gesture drops the state of the last one, which can end without a pointerup, e.g. under a context
				// menu, or with an early return in onPointerUp after a swipe or a pinch
				pointerCache.clear();
				pinchDetails = null;
				prevDiff = 0;
				hasDragged = false;
				peek = 0;
				dragPositions.length = 0;
			}
			if (zoomed) {
				// Stop the transition where it is, the drag moves the image without one
				const img = bpImg.getBoundingClientRect();
				const wrap = bpImg.parentNode.getBoundingClientRect();
				scale = img.width / activeDimensions[0];
				translate = [img.left + img.width / 2 - wrap.left - wrap.width / 2, img.top + img.height / 2 - wrap.top - wrap.height / 2];
			}
			pointerDown = true;
			pointerCache.set(e.pointerId, e);
			dragStart = e;
			dragStartTranslate = translate;
		}
	};

	// On drag, update image translate val
	const onPointerMove = (e) => {
		if (pointerCache.size > 1) {
			// Two pointers pinch
			pointerDown = false;
			const { noPinch } = opts;
			if (typeof noPinch == 'function' ? noPinch(props.container) : noPinch) {
				return;
			}

			// Update event in cache and get values
			const [p1, p2] = pointerCache.set(e.pointerId, e).values();

			// The distance between the two pointers
			const curDiff = Math.hypot(p1.clientX - p2.clientX, p1.clientY - p2.clientY);

			// Cache the original pinch center
			pinchDetails = pinchDetails || {
				clientX: (p1.clientX + p2.clientX) / 2, clientY: (p1.clientY + p2.clientY) / 2
			};

			// Scale the image by the same ratio as the distance, so it follows the fingers
			changeZoom(prevDiff ? curDiff / prevDiff - 1 : 0, pinchDetails);

			// Cache the distance for the next move event
			prevDiff = curDiff;
			return;
		}

		// A release outside the image, such as over a button, sends no pointerup here, so a move without a pressed button ends the drag
		if (!e.buttons) {
			pointerDown = false;
		}

		if (!pointerDown) {
			return;
		}

		let x = e.clientX;
		let y = e.clientY;

		// Store positions for drag inertia
		dragPositions.push({ x, y });
		// Overall drag diff from start location
		x -= dragStart.clientX;
		y -= dragStart.clientY;

		// A move of more than 5px is a drag. Its value is the axis it starts on, 1 for the horizontal one and 2 for the
		// vertical one. The wrap captures the pointer, so the drag also gets the moves and the release outside it
		if (!hasDragged && Math.hypot(x, y) > 5) {
			hasDragged = Math.abs(x) > Math.abs(y) ? 1 : 2;
			e.currentTarget.setPointerCapture(e.pointerId);
		}

		if (hasDragged && !closing) {
			// A drag to a side shows the item on the side that it opens. On each move, as its image can load during the drag
			if (!zoomed && hasDragged < 2) {
				peek = props.peek(x < 0 ? 1 : -1);
			}
			// A zoomed image moves in its bounds. Another one follows the pointer on the axis of the drag, the release
			// changes the item or closes the gallery, see onPointerUp
			translate = zoomed
				? boundTranslateValues([dragStartTranslate[0] + x, dragStartTranslate[1] + y])
				: hasDragged < 2 ? [x, 0] : opts.persistent ? translate : [0, y];
		}
	};

	// The browser took the pointer, such as for a system gesture or to scroll the page, so the drag or the pinch ends
	// without a tap, and an image that followed the pointer goes back
	const onPointerCancel = (e) => {
		pointerCache.delete(e.pointerId);
		pointerDown = prevDiff = 0;
		zoomed || (translate = [0, 0]);
	};

	const onPointerUp = function(e) {
		// The end of a pinch is not a tap, and the next gesture clears pinchDetails. A drag that changed the item or lost
		// its button has ended too, so pointer events don't carry over to the next image
		if (pinchDetails || !pointerDown) {
			return onPointerCancel(e);
		}

		pointerCache.delete(e.pointerId);
		pointerDown = false;

		if (zoomed && hasDragged) {
			// Add drag inertia / snap back to bounds
			const [posOne, posTwo, posThree] = dragPositions.slice(-3);
			// A short flick may have fewer than three moves, it gets no inertia
			if (posThree && Math.hypot(posTwo.x - posThree.x, posTwo.y - posThree.y) > 5) {
				translate = boundTranslateValues([translate[0] - (posOne.x - posThree.x) * 5, translate[1] - (posOne.y - posThree.y) * 5]);
			}
		} else if (hasDragged) {
			// The image that followed the pointer: more than 90px up or down closes the gallery, and more than 60px to a
			// side changes the item. A shorter drag, or one of the only item, goes back
			const [x, y] = translate;
			if (Math.abs(y) > 90) {
				props.close();
			} else {
				Math.abs(x) > 60 && swipe(x);
				translate = [0, 0];
			}
		} else if ((e.target !== this || opts.persistent) && !opts.onImageClick?.(props.container, activeItem)) {
			// Not a tap on the space around the image, which closes the gallery in onClick
			if (zoomed) {
				const wrap = this.closest('.bp-wrap');
				wrap.addEventListener('click', dropClick, { capture: true, once: true });
				wrap.addEventListener('pointerdown', () => wrap.removeEventListener('click', dropClick, true), { capture: true, once: true });
			}
			changeZoom(zoomed ? -maxZoom : maxZoom, e);
		}
	};

	// The click of a tap comes after its pointerup. Once the tap zooms out, a small screen shows the controls it hides while
	// zoomed, and the click must not press the one under the finger. So the gallery drops the next click out of the image,
	// up to the next press
	const dropClick = (e) => {
		if (!bpImg.parentNode.contains(e.target)) {
			e.stopPropagation();
			e.preventDefault();
		}
	};

	// Close when the space around the image is clicked. On click, not on pointerup: a tap sends its click after the pointerup,
	// and without an outro, such as with reduced motion, the gallery is gone by then and the click opens the link under it
	const onClick = function (e) {
		if (e.target === this && !hasDragged && !opts.persistent) {
			props.close();
		}
	};

	const onMount = (node) => {
		bpImg = node;

		// Decode initial image before rendering. In a microtask: on open, the gallery measures its stage and reads its gap
		// after its items are made, and the choice of a srcset candidate needs the size the item fits in
		queueMicrotask(() => props.loadImage(activeItem).then(() => {
			naturalWidth = activeItem.width || 0;
			loaded = true;
			props.preloadNext();
		}));
		// Show loading indicator if needed
		setTimeout(() => {
			showLoader = !loaded;
		}, 250);
	};

</script>

<!-- In the capture phase, before the page, see onKeydown in bigger-picture.svelte -->
<svelte:window on:keydown|capture={onKeydown} />

<div
	class="bp-img-wrap"
	role="none"
	on:pointerdown={onPointerDown}
	on:pointermove={onPointerMove}
	on:pointerup={onPointerUp}
	on:pointercancel={onPointerCancel}
	on:click={onClick}
	class:bp-close={closing && opts.zoom || peek && pointerDown}
>
	<div
		use:onMount
		class="bp-img"
		class:bp-drag={pointerDown || prevDiff}
		class:bp-canzoom={maxZoom > 1 && activeDimensions[0] * scale < naturalWidth}
		style:background-image={shown ? null : getThumbBackground(activeItem)}
		style:transform="translate3d({translate[0]}px, {translate[1]}px, 0) scale({scale})"
		style="
			width:{activeDimensions[0]}px;
			height:{activeDimensions[1]}px;
		"
	>
		{#if loaded}
			<img
				use:addAttributes={activeItem.attr}
				sizes={activeItem.sizes || opts.sizes || `${Math.max(sizes, activeDimensions[0])}px`}
				alt={activeItem.alt || ''}
				on:load={(e) => e.target.decode().then(show, show)}
				on:error={(error) => opts.onError?.(props.container, activeItem, error)}
			/>
		{/if}
		{#if showLoader}
			<Loading {activeItem} {loaded} {closing} />
		{/if}
	</div>
	<!-- The item next to the image moves with it during a drag to a side. On release, the new slide starts in its place, -->
	<!-- or it goes back with the image. Two backgrounds: the preloaded image of an image item, on the thumbnail -->
	<!-- Not next to a zoomed image, such as after a pinch during the drag. Only the transform changes on each move -->
	{#if peek && !zoomed}
		<div
			class="bp-img bp-peek"
			class:bp-drag={pointerDown}
			style:transform="translate3d({translate[0] + peek[2] * containerWidth}px, 0, 0)"
			style="
				width:{peek[1][0]}px;
				height:{peek[1][1]}px;
				background-image:{[!!peek[0].preload && { thumb: peek[0].attr }, peek[0]].map(getThumbBackground).filter(Boolean)}
			"
			on:transitionend={() => (peek = 0)}
		></div>
	{/if}
</div>
