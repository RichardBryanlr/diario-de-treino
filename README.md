# Diário de treino

App para anotar treinos de academia: treinos com séries, peso, repetições e falha, cronômetro de descanso, calendário dos dias treinados e evolução das cargas nos últimos 3 meses.

## Como funciona

- `docs/` é o app (uma página web) publicado no **GitHub Pages**.
- `android/` é um app Android simples que abre essa página. Por isso, **toda alteração em `docs/` chega no celular sozinha**, sem reinstalar o APK.
- O workflow **Gerar APK** compila o APK e o publica em **Releases** sempre que algo em `android/` muda (ou manualmente, em *Actions → Gerar APK → Run workflow*).

## Instalar

Baixe o APK mais recente em **Releases → DiarioDeTreino.apk** e abra no celular (permita "instalar apps desconhecidos" se o Android pedir).

## Seus dados

Os treinos ficam salvos no próprio celular. Use **Perfil → Copiar backup** de vez em quando e guarde o texto em algum lugar; para levar a outro aparelho, use **Restaurar backup**.
