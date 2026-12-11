# Repository conventions

Use this table when a Mosagix project is ready to live in the organisation. Do not publish a personal `xhalif*` name as the public Mosagix repo.

## Already public

| Name | What it is |
| --- | --- |
| [`.github`](https://github.com/mosagix/.github) | Profil et politiques de l’organisation |
| [`safework-ai`](https://github.com/mosagix/safework-ai) | Plateforme de sécurité EPI (vision, FastAPI, React) |
| [`mimir`](https://github.com/mosagix/mimir) | Copilote vocal local, français d’abord |
| [`MaxinusIA`](https://github.com/mosagix/MaxinusIA) | Assistant vocal local (Ollama, Whisper, Kokoro) |

Prefer lowercase hyphenated names for **new** repos (`safework-ai`, not `SafeWorkAI`). `MaxinusIA` stays as-is to avoid breaking clones.

## Not public yet (personal accounts)

| Future name | What it is | Today (personal, still private) |
| --- | --- | --- |
| `website` | Site public [mosagix.com](https://www.mosagix.com) | `Salif50/xhalifweb` |
| `website-api` | API NestJS (admin, contenu, réservations) | `Salif50/xhalifwebbackend` |
| `agrihubx` | Produit AgriTech | `Salif50/webagrihubx` |
| `sellix` | Produit commerce | `Salif50/selix-web` |
| `mosagix-pay` | Paiements | `Salif50/mosagix-pay` |

Keep product names lowercase, hyphenated, without the `mosagix-` prefix except when the product is actually called that (`mosagix-pay`).

## First public repository

This `.github` repo is the organisation profile. It is meant to be public. Product and site repositories stay **private** until `core` decides to open them.

## Transfer checklist

When moving a personal repo into `mosagix`:

1. Rename it to the public name **before** or **during** transfer.
2. Confirm `.env` and secrets are not in git history (or rotate them).
3. Set team permissions (`core` admin, `engineering` write).
4. Add a real description and topics (`ai`, `guinea`, `research`, …).
5. Leave it private on first transfer. Public comes later.
