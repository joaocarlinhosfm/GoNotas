# Notas Rápidas — Gestão de Armazém (PWA)

Aplicação web progressiva (PWA) leve, desenvolvida em **HTML, CSS e JavaScript puro**, pensada para ser instalada no ecrã inicial do Android. Permite apontar rapidamente tarefas, faltas de material ou lembretes urgentes no armazém e sincronizá-los em tempo real com o dashboard da aplicação principal de gestão através do **Firebase Realtime Database**.

## Funcionalidades

- **Registo rápido no telemóvel:** Interface minimalista focada em velocidade de introdução com uma mão.
- **Categorização:** Classificação por `Geral`, `Material` ou `Urgente`.
- **Sincronização em tempo real:** Qualquer nota criada, concluída ou apagada reflete-se de imediato no dashboard da aplicação de gestão (e vice-versa).
- **Indicador de ligação real:** Monitoriza o estado da ligação ao Firebase (`.info/connected`).
- **Instalável no Android (PWA):** Funciona em ecrã inteiro sem barra do browser graças ao `manifest.json` e ao `sw.js`.

## Estrutura de Ficheiros

```text
/
├── index.html      # Interface, estilos e ligação ao Firebase Realtime Database
├── manifest.json   # Metadados e configuração de instalação Android (PWA)
├── sw.js           # Service Worker para cache base e requisito de instalação
├── icon-192.png    # Ícone da aplicação (192x192 px)
├── icon-512.png    # Ícone da aplicação (512x512 px)
└── README.md       # Documentação do projeto
