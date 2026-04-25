<script lang="ts">
	import { onMount } from 'svelte';

	const W = 400;
	const H = 600;
	const GRAVITY = 0.4;
	const JUMP_V = -13;
	const SPRING_V = -23;
	const MOVE_A = 0.7;
	const MAX_VX = 6;
	const FRICTION = 0.86;
	const PLAT_W = 70;
	const PLAT_H = 14;

	type PType = 'normal' | 'moving' | 'breaking' | 'spring';
	type Platform = {
		x: number;
		y: number;
		w: number;
		type: PType;
		vx: number;
		broken: boolean;
		breakTimer: number;
	};

	let canvas: HTMLCanvasElement;
	let ctx: CanvasRenderingContext2D;
	let juImage: HTMLImageElement;
	let imgLoaded = false;

	const player = {
		x: W / 2 - 22,
		y: H - 200,
		vx: 0,
		vy: 0,
		w: 48,
		h: 48,
		facing: 1 as 1 | -1
	};
	let platforms: Platform[] = [];
	let cameraTop = 0;

	let score = $state(0);
	let highScore = $state(0);
	let gameOver = $state(false);
	let started = $state(false);

	const keys: Record<string, boolean> = {};

	function rand(a: number, b: number) {
		return a + Math.random() * (b - a);
	}

	function spawnPlatform(y: number): Platform {
		const w = PLAT_W;
		const x = 8 + Math.random() * (W - w - 16);
		const alt = -y;
		let type: PType = 'normal';
		const r = Math.random();
		if (alt > 700 && r < 0.06) type = 'spring';
		else if (alt > 1000 && r < 0.18) type = 'moving';
		else if (alt > 2000 && r < 0.18) type = 'breaking';
		return {
			x,
			y,
			w,
			type,
			vx: type === 'moving' ? (Math.random() < 0.5 ? -1 : 1) * rand(1, 2.5) : 0,
			broken: false,
			breakTimer: 0
		};
	}

	function init() {
		player.x = W / 2 - player.w / 2;
		player.y = H - 200;
		player.vx = 0;
		player.vy = JUMP_V;
		player.facing = 1;
		cameraTop = 0;
		score = 0;
		gameOver = false;
		platforms = [];
		platforms.push({
			x: W / 2 - 35,
			y: H - 60,
			w: PLAT_W,
			type: 'normal',
			vx: 0,
			broken: false,
			breakTimer: 0
		});
		let y = H - 100;
		while (y > -2500) {
			y -= rand(55, 95);
			platforms.push(spawnPlatform(y));
		}
	}

	function update() {
		if (!started || gameOver) return;

		const leftKey = keys['ArrowLeft'] || keys['a'] || keys['A'] || keys['q'] || keys['Q'];
		const rightKey = keys['ArrowRight'] || keys['d'] || keys['D'];
		if (leftKey) {
			player.vx -= MOVE_A;
			player.facing = -1;
		}
		if (rightKey) {
			player.vx += MOVE_A;
			player.facing = 1;
		}
		if (!leftKey && !rightKey) player.vx *= FRICTION;
		player.vx = Math.max(-MAX_VX, Math.min(MAX_VX, player.vx));

		player.vy += GRAVITY;
		if (player.vy > 13) player.vy = 13;

		player.x += player.vx;
		player.y += player.vy;

		if (player.x + player.w < 0) player.x = W;
		else if (player.x > W) player.x = -player.w;

		if (player.vy > 0) {
			const prevBottom = player.y + player.h - player.vy;
			const curBottom = player.y + player.h;
			for (const p of platforms) {
				if (p.broken) continue;
				if (
					curBottom >= p.y &&
					prevBottom <= p.y + 2 &&
					player.x + player.w > p.x + 4 &&
					player.x < p.x + p.w - 4
				) {
					if (p.type === 'breaking') {
						p.broken = true;
					} else if (p.type === 'spring') {
						player.vy = SPRING_V;
						player.y = p.y - player.h;
					} else {
						player.vy = JUMP_V;
						player.y = p.y - player.h;
					}
					break;
				}
			}
		}

		for (const p of platforms) {
			if (p.type === 'moving' && !p.broken) {
				p.x += p.vx;
				if (p.x < 0) {
					p.x = 0;
					p.vx *= -1;
				} else if (p.x + p.w > W) {
					p.x = W - p.w;
					p.vx *= -1;
				}
			}
			if (p.broken) p.breakTimer += 1;
		}

		if (player.y - cameraTop < H / 2) {
			cameraTop = player.y - H / 2;
		}
		score = Math.max(score, Math.floor(-cameraTop));

		platforms = platforms.filter((p) => p.y - cameraTop < H + 200 && p.breakTimer < 30);

		let topY = platforms.reduce((m, p) => Math.min(m, p.y), H);
		while (topY > cameraTop - 200) {
			topY -= rand(55, 95);
			platforms.push(spawnPlatform(topY));
		}

		if (player.y - cameraTop > H + 80) {
			gameOver = true;
			if (score > highScore) {
				highScore = score;
				try {
					localStorage.setItem('doodleju-hi', String(highScore));
				} catch {
					/* ignore */
				}
			}
		}
	}

	function drawBackground() {
		ctx.fillStyle = '#fff8de';
		ctx.fillRect(0, 0, W, H);

		ctx.strokeStyle = '#c4d1de';
		ctx.lineWidth = 1;
		const lineSpacing = 26;
		const offset = (((-cameraTop * 0.25) % lineSpacing) + lineSpacing) % lineSpacing;
		for (let y = -lineSpacing + offset; y < H + lineSpacing; y += lineSpacing) {
			ctx.beginPath();
			ctx.moveTo(0, y);
			ctx.lineTo(W, y);
			ctx.stroke();
		}

		ctx.strokeStyle = '#e6a8a8';
		ctx.lineWidth = 1.5;
		ctx.beginPath();
		ctx.moveTo(34, 0);
		ctx.lineTo(34, H);
		ctx.stroke();
		ctx.strokeStyle = '#f0bdbd';
		ctx.beginPath();
		ctx.moveTo(38, 0);
		ctx.lineTo(38, H);
		ctx.stroke();
	}

	function drawPlatform(p: Platform) {
		const sy = p.y - cameraTop;
		if (sy < -PLAT_H || sy > H + PLAT_H) return;
		if (p.broken) {
			const t = p.breakTimer;
			ctx.save();
			ctx.globalAlpha = Math.max(0, 1 - t / 30);
			ctx.fillStyle = '#8a6a3a';
			ctx.fillRect(p.x, sy + t, p.w / 2 - 4, 12);
			ctx.fillRect(p.x + p.w / 2 + 4, sy + t * 1.2, p.w / 2 - 4, 12);
			ctx.restore();
			return;
		}

		let top = '#7ec850';
		let bot = '#4f9e2c';
		if (p.type === 'moving') {
			top = '#5fb4f0';
			bot = '#2a7fbf';
		} else if (p.type === 'breaking') {
			top = '#d8b27a';
			bot = '#8a6a3a';
		}

		ctx.fillStyle = bot;
		ctx.fillRect(p.x, sy + 4, p.w, PLAT_H - 4);
		ctx.fillStyle = top;
		ctx.fillRect(p.x, sy, p.w, 8);

		ctx.strokeStyle = '#222';
		ctx.lineWidth = 2;
		ctx.strokeRect(p.x, sy, p.w, PLAT_H);

		ctx.strokeStyle = 'rgba(255,255,255,0.55)';
		ctx.lineWidth = 1.5;
		ctx.beginPath();
		ctx.moveTo(p.x + 6, sy + 3);
		ctx.lineTo(p.x + p.w - 10, sy + 3);
		ctx.stroke();

		if (p.type === 'spring') {
			const sx = p.x + p.w / 2 - 7;
			ctx.fillStyle = '#bbb';
			ctx.fillRect(sx - 3, sy - 17, 20, 5);
			ctx.strokeStyle = '#222';
			ctx.lineWidth = 2;
			ctx.strokeRect(sx - 3, sy - 17, 20, 5);
			ctx.beginPath();
			ctx.moveTo(sx, sy);
			for (let i = 0; i < 4; i++) {
				ctx.lineTo(sx + (i % 2 === 0 ? 14 : 0), sy - 3 - i * 3);
			}
			ctx.stroke();
		}
	}

	function drawPlayer() {
		const sx = player.x;
		const sy = player.y - cameraTop;

		ctx.strokeStyle = '#222';
		ctx.lineWidth = 2;
		ctx.lineCap = 'round';

		const cx = sx + player.w / 2;
		const cy = sy + player.h / 2 + 4;
		const armOffset = player.facing === 1 ? 1 : -1;

		ctx.beginPath();
		ctx.moveTo(cx - 12 * armOffset, cy + 6);
		ctx.lineTo(cx - 18 * armOffset, cy + 14);
		ctx.moveTo(cx + 14 * armOffset, cy + 4);
		ctx.lineTo(cx + 22 * armOffset, cy + (player.vy < 0 ? -4 : 12));
		ctx.stroke();

		ctx.beginPath();
		ctx.moveTo(cx - 8, cy + 18);
		ctx.lineTo(cx - 10, cy + 26);
		ctx.moveTo(cx + 8, cy + 18);
		ctx.lineTo(cx + 10, cy + 26);
		ctx.stroke();

		if (imgLoaded) {
			ctx.save();
			if (player.facing === -1) {
				ctx.translate(sx + player.w, sy);
				ctx.scale(-1, 1);
			} else {
				ctx.translate(sx, sy);
			}

			ctx.save();
			ctx.beginPath();
			ctx.arc(player.w / 2, player.h / 2, player.w / 2 - 1, 0, Math.PI * 2);
			ctx.closePath();
			ctx.clip();
			ctx.drawImage(juImage, 0, 0, player.w, player.h);
			ctx.restore();

			ctx.strokeStyle = '#222';
			ctx.lineWidth = 2;
			ctx.beginPath();
			ctx.arc(player.w / 2, player.h / 2, player.w / 2 - 1, 0, Math.PI * 2);
			ctx.stroke();

			ctx.restore();
		} else {
			ctx.fillStyle = '#f0c870';
			ctx.beginPath();
			ctx.arc(cx, sy + player.h / 2, player.w / 2 - 1, 0, Math.PI * 2);
			ctx.fill();
			ctx.stroke();
		}
	}

	function drawHud() {
		ctx.fillStyle = '#222';
		ctx.font = 'bold 26px "Comic Sans MS", "Marker Felt", system-ui, cursive';
		ctx.textAlign = 'left';
		ctx.fillText(`${score}`, 50, 34);
		ctx.font = '14px "Comic Sans MS", "Marker Felt", system-ui, cursive';
		ctx.fillStyle = '#666';
		ctx.fillText(`best ${highScore}`, 50, 52);
	}

	function drawOverlay(title: string, lines: string[]) {
		ctx.fillStyle = 'rgba(255, 248, 222, 0.88)';
		ctx.fillRect(20, H / 2 - 110, W - 40, 220);
		ctx.strokeStyle = '#222';
		ctx.lineWidth = 2;
		ctx.strokeRect(20, H / 2 - 110, W - 40, 220);

		ctx.textAlign = 'center';
		ctx.fillStyle = '#222';
		ctx.font = 'bold 36px "Comic Sans MS", "Marker Felt", system-ui, cursive';
		ctx.fillText(title, W / 2, H / 2 - 60);

		ctx.font = '17px "Comic Sans MS", "Marker Felt", system-ui, cursive';
		lines.forEach((line, i) => {
			ctx.fillText(line, W / 2, H / 2 - 20 + i * 26);
		});
	}

	function draw() {
		drawBackground();
		for (const p of platforms) drawPlatform(p);
		drawPlayer();
		drawHud();
		if (!started) {
			drawOverlay('Doodle Ju', [
				'← → ou A/D pour bouger',
				'ESPACE pour jouer',
				'',
				'que la chute commence'
			]);
		} else if (gameOver) {
			drawOverlay('Game Over', [
				`score : ${score}`,
				`best : ${highScore}`,
				'',
				'ESPACE pour rejouer'
			]);
		}
	}

	function loop() {
		update();
		draw();
		requestAnimationFrame(loop);
	}

	onMount(() => {
		ctx = canvas.getContext('2d')!;

		juImage = new Image();
		juImage.onload = () => {
			imgLoaded = true;
		};
		juImage.src = '/ju.png';

		try {
			const hi = localStorage.getItem('doodleju-hi');
			if (hi) highScore = parseInt(hi, 10) || 0;
		} catch {
			/* ignore */
		}

		init();

		const onKeyDown = (e: KeyboardEvent) => {
			keys[e.key] = true;
			if (e.key === ' ' || e.code === 'Space') {
				if (!started) {
					started = true;
					init();
				} else if (gameOver) {
					init();
				}
				e.preventDefault();
			}
			if (['ArrowLeft', 'ArrowRight', 'ArrowUp', 'ArrowDown'].includes(e.key)) {
				e.preventDefault();
			}
		};
		const onKeyUp = (e: KeyboardEvent) => {
			keys[e.key] = false;
		};

		const onTouchStart = (e: TouchEvent) => {
			const t = e.touches[0];
			const rect = canvas.getBoundingClientRect();
			const localX = t.clientX - rect.left;
			if (!started) {
				started = true;
				init();
				return;
			}
			if (gameOver) {
				init();
				return;
			}
			if (localX < rect.width / 2) keys['ArrowLeft'] = true;
			else keys['ArrowRight'] = true;
		};
		const onTouchEnd = () => {
			keys['ArrowLeft'] = false;
			keys['ArrowRight'] = false;
		};

		window.addEventListener('keydown', onKeyDown);
		window.addEventListener('keyup', onKeyUp);
		canvas.addEventListener('touchstart', onTouchStart, { passive: true });
		canvas.addEventListener('touchend', onTouchEnd);

		requestAnimationFrame(loop);

		return () => {
			window.removeEventListener('keydown', onKeyDown);
			window.removeEventListener('keyup', onKeyUp);
			canvas.removeEventListener('touchstart', onTouchStart);
			canvas.removeEventListener('touchend', onTouchEnd);
		};
	});
</script>

<svelte:head>
	<title>Doodle Ju</title>
</svelte:head>

<main>
	<canvas bind:this={canvas} width={W} height={H} aria-label="Doodle Ju game"></canvas>
	<p class="hint">← → / A·D — espace pour démarrer</p>
</main>

<style>
	main {
		min-height: 100dvh;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: 12px;
		background: #f0e9c4;
		font-family: 'Comic Sans MS', 'Marker Felt', system-ui, cursive;
	}

	canvas {
		width: min(400px, 96vw);
		height: auto;
		aspect-ratio: 400 / 600;
		border: 3px solid #222;
		border-radius: 10px;
		box-shadow: 6px 6px 0 #222;
		background: #fff8de;
		touch-action: none;
	}

	.hint {
		color: #555;
		font-size: 14px;
		margin: 0;
	}
</style>
