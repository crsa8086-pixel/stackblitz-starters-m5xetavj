This is a [Next.js](https://nextjs.org/) project bootstrapped with [`create-next-app`](https://github.com/vercel/next.js/tree/canary/packages/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/basic-features/font-optimization) to automatically optimize and load Inter, a custom Google Font.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js/) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.

import * as THREE from 'three';

// --- 1. الإعدادات الأساسية ---
const scene = new THREE.Scene();
scene.background = new THREE.Color(0x87CEEB); // لون السماء

const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.setSize(window.innerWidth, window.innerHeight);
renderer.shadowMap.enabled = true;
document.body.appendChild(renderer.domElement);

// إضاءة
const ambientLight = new THREE.AmbientLight(0xffffff, 0.6);
scene.add(ambientLight);

const sunLight = new THREE.DirectionalLight(0xffffff, 1);
sunLight.position.set(5, 10, 5);
sunLight.castShadow = true;
scene.add(sunLight);

// --- 2. بناء العناصر ---

// الملعب
const ground = new THREE.Mesh(
    new THREE.PlaneGeometry(100, 100),
        new THREE.MeshPhongMaterial({ color: 0x2e7d32 })
        );
        ground.rotation.x = -Math.PI / 2;
        ground.receiveShadow = true;
        scene.add(ground);

        // المرمى والشباك
        const goalGroup = new THREE.Group();
        const netMaterial = new THREE.MeshBasicMaterial({ color: 0xffffff, wireframe: true, transparent: true, opacity: 0.3 });
        const netMesh = new THREE.Mesh(new THREE.BoxGeometry(8, 5, 1), netMaterial);
        netMesh.position.set(0, 2.5, -20);
        scene.add(netMesh);

        // حارس المرمى
        const keeper = new THREE.Mesh(
            new THREE.BoxGeometry(1, 2, 0.5),
                new THREE.MeshPhongMaterial({ color: 0xd32f2f })
                );
                keeper.position.set(0, 1, -19);
                scene.add(keeper);

                // الكرة
                const ball = new THREE.Mesh(
                    new THREE.SphereGeometry(0.35, 32, 32),
                        new THREE.MeshPhongMaterial({ color: 0xffffff })
                        );
                        ball.castShadow = true;
                        scene.add(ball);

                        // --- 3. الأصوات (برمجية) ---
                        const audioCtx = new (window.AudioContext || window.webkitAudioContext)();
                        function playEffect(freq, type, duration) {
                            const osc = audioCtx.createOscillator();
                                const gain = audioCtx.createGain();
                                    osc.type = type;
                                        osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
                                            gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + duration);
                                                osc.connect(gain);
                                                    gain.connect(audioCtx.destination);
                                                        osc.start(); osc.stop(audioCtx.currentTime + duration);
                                                        }

                                                        // --- 4. حركة اللعبة والفيزياء ---
                                                        let score = 0;
                                                        let isKicking = false;
                                                        let vel = new THREE.Vector3();
                                                        let curve = 0; 
                                                        let keeperDir = 1;

                                                        function resetBall() {
                                                            isKicking = false;
                                                                ball.position.set(0, 0.35, 6);
                                                                    vel.set(0,0,0);
                                                                    }

                                                                    resetBall();
                                                                    camera.position.set(0, 3, 12);

                                                                    window.addEventListener('mousedown', (e) => {
                                                                        if (isKicking) return;
                                                                            isKicking = true;
                                                                                
                                                                                    // حساب الزاوية بناءً على مكان الماوس
                                                                                        const x = (e.clientX / window.innerWidth) * 2 - 1;
                                                                                            const y = -(e.clientY / window.innerHeight) * 2 + 1;
                                                                                                
                                                                                                    vel.set(x * 0.12, 0.15 + (y * 0.05), -0.45);
                                                                                                        curve = -x * 0.04; // تأثير R2
                                                                                                            
                                                                                                                playEffect(100, 'sine', 0.2); // صوت الركلة
                                                                                                                });

                                                                                                                function animate() {
                                                                                                                    requestAnimationFrame(animate);

                                                                                                                        // تحريك الحارس
                                                                                                                            keeper.position.x += 0.04 * keeperDir;
                                                                                                                                if (Math.abs(keeper.position.x) > 3.5) keeperDir *= -1;

                                                                                                                                    if (isKicking) {
                                                                                                                                            ball.position.add(vel);
                                                                                                                                                    vel.y -= 0.005; // جاذبية
                                                                                                                                                            vel.x += curve; // انحناء R2
                                                                                                                                                                    ball.rotation.x -= 0.2;
                                                                                                                                                                            ball.rotation.z += curve * 5;

                                                                                                                                                                                    // اصطدام بالحارس
                                                                                                                                                                                            if (ball.position.distanceTo(keeper.position) < 0.8) {
                                                                                                                                                                                                        vel.z *= -0.4; vel.x += 0.1;
                                                                                                                                                                                                                    document.getElementById('feedback').innerText = "صدة مذهلة!";
                                                                                                                                                                                                                            }

                                                                                                                                                                                                                                    // هدف واهتزاز الشباك
                                                                                                                                                                                                                                            if (ball.position.z < -19.5 && Math.abs(ball.position.x) < 4 && ball.position.y < 5) {
                                                                                                                                                                                                                                                        score++;
                                                                                                                                                                                                                                                                    document.getElementById('score').innerText = score;
                                                                                                                                                                                                                                                                                document.getElementById('feedback').innerText = "جووووووول!";
                                                                                                                                                                                                                                                                                            playEffect(300, 'triangle', 0.5);
                                                                                                                                                                                                                                                                                                        
                                                                                                                                                                                                                                                                                                                    // اهتزاز بسيط للشباك
                                                                                                                                                                                                                                                                                                                                netMesh.position.z -= 0.2;
                                                                                                                                                                                                                                                                                                                                            setTimeout(() => netMesh.position.z = -20, 100);
                                                                                                                                                                                                                                                                                                                                                        
                                                                                                                                                                                                                                                                                                                                                                    resetBall();
                                                                                                                                                                                                                                                                                                                                                                            }

                                                                                                                                                                                                                                                                                                                                                                                    if (ball.position.y < 0 || ball.position.z < -25) resetBall();
                                                                                                                                                                                                                                                                                                                                                                                        }

                                                                                                                                                                                                                                                                                                                                                                                            renderer.render(scene, camera);
                                                                                                                                                                                                                                                                                                                                                                                            }

                                                                                                                                                                                                                                                                                                                                                                                            animate();
                                                                                                                                                                                                                                                                                                                                                                                            