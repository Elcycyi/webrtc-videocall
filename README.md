# ZhunusovCall — видеозвонок 1 на 1

Веб-сайт для видеособеседований один на один на WebRTC.

**Автор:** Aazam Zhunusov
**Сайт:** https://elcycyi.github.io/webrtc-videocall/

## Как пользоваться

Откройте сайт в двух окнах (или у двух человек) и нажмите «Начать звонок» в обоих.

## Технологии

- React + Vite + TypeScript
- WebRTC (`RTCPeerConnection`, STUN-сервер Google)
- WebSocket signaling: `wss://inai-col3.fishrungames.com/signaling/`
- GitHub Pages + GitHub Actions для деплоя

## Запуск локально

```
npm install
npm run dev
```
