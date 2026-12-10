# SaveGuard

Sistema de controlo de acesso por reconhecimento facial, pensado para pequenos negócios e organizações em Moçambique. O código-fonte é privado. Este repositório serve só para apresentar o projecto.

Demo online: https://saveguard.onrender.com/

## O que faz

- Reconhecimento facial feito no browser, com prova de vida (a pessoa tem de piscar os olhos), para que uma fotografia ou um ecrã não passem
- Confirmação no servidor antes de abrir qualquer porta
- Abre fechaduras reais, com relés Wi-Fi, relés USB ou Raspberry Pi
- Registo de entradas e alertas por e-mail, Telegram e webhook quando aparece um desconhecido
- Vários clientes no mesmo serviço, com papéis (proprietário, administrador e operador) e planos
- Modo quiosque para a porta de entrada

## Privacidade

O vector do rosto é gerado no dispositivo. O servidor guarda só esse vector, uma miniatura e as capturas dos eventos, e não as imagens completas dos rostos.

## Stack

FastAPI, React, TypeScript, Tailwind, TensorFlow.js, PostgreSQL, WebSockets e Docker.

## Estado

Em desenvolvimento activo.

## Contacto

Stélvio Chibuco (CyberGorilla), Xai-Xai, Moçambique.
Portefólio: https://stelvio-chibuco.netlify.app/
