<p align="center">
  <img src="docs/banner.svg" alt="Cursor Rules Pack banner" width="100%" />
</p>

<h1 align="center">cursor-rules-pack</h1>

<p align="center">
  <strong>EN</strong> Example .cursor/rules snippets for engineering workflows<br/>
  <strong>PT</strong> Exemplos .cursor/rules para workflows de engenharia
</p>

<p align="center">
  <a href="https://github.com/manansbdb/cursor-rules-pack/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge" alt="MIT" /></a>
  <img src="https://img.shields.io/badge/lang-EN%20%7C%20PT-3b82f6?style=for-the-badge" alt="EN PT" />
  <img src="https://img.shields.io/badge/Cursor-000000?style=for-the-badge" alt="Cursor" />
  <a href="#support--apoio"><img src="https://img.shields.io/badge/donate-BTC-f59e0b?style=for-the-badge" alt="Donate BTC" /></a>
</p>

---

## What it does / Para que serve

| English | Português |
|---------|-----------|
| Example **Cursor rules** (`.mdc`) for engineering, testing, and docs workflows. | Exemplos de **regras Cursor** (`.mdc`) para engenharia, testes e docs. |
| Copy into `.cursor/rules/` and adapt to your team. | Copia para `.cursor/rules/` e adapta à tua equipa. |

```mermaid
flowchart LR
  A["rules/*.mdc"] --> B["🧠 Cursor agent"]
  B --> C["🛠 Consistent edits"]
  C --> D["✅ Safer PRs"]
  style A fill:#111827,stroke:#000,color:#fff
  style B fill:#6366f1,stroke:#4338ca,color:#fff
  style C fill:#f59e0b,stroke:#b45309,color:#fff
  style D fill:#22c55e,stroke:#15803d,color:#fff
```

---

## Install / Instalação

### 1) Clone / Clona

```bash
git clone https://github.com/manansbdb/cursor-rules-pack.git
cd cursor-rules-pack
```

### 2) Apply / Aplica

```bash
mkdir -p /path/to/your-project/.cursor/rules
cp rules/*.mdc /path/to/your-project/.cursor/rules/
```

### Requirements / Requisitos

- `git`
- [Cursor](https://cursor.com/) editor (optional — files are plain text)

---

## Quick start / Início rápido

```bash
git clone https://github.com/manansbdb/cursor-rules-pack.git
mkdir -p .cursor/rules
cp cursor-rules-pack/rules/*.mdc .cursor/rules/
```

---

## Contents / Conteúdos

| Path | Purpose / Função |
|------|------------------|
| `rules/engineering.mdc` | Engineering defaults |
| `rules/testing.mdc` | Testing guidance |
| `rules/docs.mdc` | Docs guidance |
| `SUPPORT.md` | Donations / Doações |

---

## Project layout / Estrutura

```text
cursor-rules-pack/
├── docs/banner.svg
├── rules/engineering.mdc
├── rules/testing.mdc
├── rules/docs.mdc
├── SUPPORT.md
└── README.md
```

---

## Support / Apoio

Bitcoin donations welcome / Doações em Bitcoin bem-vindas:

```
bc1q0qfnlnxyum9u45stzxe0a7jnhtj4j0usfkqdjw
```

See [SUPPORT.md](./SUPPORT.md).

---

## License / Licença

[MIT](./LICENSE) © 2026 manansbdb
