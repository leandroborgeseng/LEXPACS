# Deploy no Coolify — LEX PACS

Guia para publicar o stack LEX PACS via **Docker Compose** no [Coolify](https://coolify.io).

---

## Visão geral

**Um único domínio público.** O serviço de autenticação (`auth`) roda na rede interna e é exposto pelo gateway em `/auth/`.

```mermaid
flowchart TB
  subgraph coolify [Coolify / Traefik]
    DOM[pacs.seudominio.com]
  end
  subgraph stack [docker-compose.coolify.yml]
    GW[gateway]
    VIEWER[web-viewer]
    PORTAL[portal]
    SRV[server]
    DB[(database)]
    AUTH[auth]
  end
  DOM --> GW
  GW -->|"/auth/"| AUTH
  GW --> VIEWER
  GW --> PORTAL
  GW --> SRV
  PORTAL --> SRV
  PORTAL --> DB
  SRV --> DB
  PORTAL --> AUTH
```

| Container | Público no Coolify? | Porta |
|-----------|---------------------|-------|
| **gateway** | Sim — domínio principal | 80 |
| auth | Não — proxy `/auth/` via gateway | 8080 (rede Docker) |
| web-viewer, portal, server, database | Não (rede interna) | — |
| server DICOM | Opcional — TCP `4242` no host | 4242 |

**URLs OIDC:**

| Uso | Valor |
|-----|-------|
| Browser / redirects | `https://pacs.seudominio.com/auth/realms/lex-pacs` |
| Portal → auth (rede Docker) | `http://auth:8080/auth/realms/lex-pacs` |
| Admin SSO | `https://pacs.seudominio.com/auth/admin` |

Detalhes da rede interna, proxy no host e validação: **[REDE-DOCKER.md](REDE-DOCKER.md)**.

```bash
./scripts/check-docker-network.sh
GATEWAY_URL=https://pacs.seudominio.com ./scripts/check-docker-network.sh
```

---

## 1. Preparar o repositório

Arquivos relevantes:

| Arquivo | Função |
|---------|--------|
| `docker-compose.coolify.yml` | Stack completo (fonte de verdade no Coolify) |
| `docker-compose.tls.yml` | Edge Caddy 80/443 + Let's Encrypt (VPS standalone) |
| `.env.coolify.example` | Modelo de variáveis |
| `docs/TLS-E-DOMINIO.md` | Domínio, portas 80/443 e certificados |
| `scripts/validate-coolify-env.sh` | Valida segredos antes do deploy |

```bash
cp .env.coolify.example .env.coolify
# Edite URLs e segredos
./scripts/validate-coolify-env.sh
```

---

## 2. Criar recurso no Coolify

1. **+ Add Resource** → **Docker Compose** → conectar repositório GitHub
2. **Base Directory:** `/` (raiz do repo)
3. **Docker Compose file:** `docker-compose.coolify.yml`
4. **Build Pack:** Docker Compose (build `web-viewer` e `portal`)

### Domínio (apenas um)

| Serviço | Domínio exemplo | HTTPS |
|---------|-----------------|-------|
| `gateway` | `pacs.hospital.com` | Ativado (Let's Encrypt via Traefik) |

**Não** atribua domínio ao serviço `auth`. Acesso SSO em `https://pacs.hospital.com/auth/`.

**Não** use `docker-compose.tls.yml` no Coolify — o Traefik já expõe **80/443** e emite certificados. Para VPS sem Coolify, veja [TLS-E-DOMINIO.md](./TLS-E-DOMINIO.md).

### Variáveis de ambiente (aba Environment)

Copie de `.env.coolify.example`. **Obrigatórias:**

| Variável | Exemplo |
|----------|---------|
| `OHIF_VIEWER_URL` | `https://pacs.hospital.com` |
| `PORTAL_JWT_SECRET` | segredo ≥ 32 chars |
| `POSTGRES_PASSWORD` | senha forte |
| `KEYCLOAK_ADMIN_PASSWORD` | senha forte |
| `OIDC_CLIENT_SECRET` | mesmo valor do client OIDC |
| `COOKIE_SECURE` | `true` |

**Opcionais** (derivadas automaticamente se omitidas):

| Variável | Padrão |
|----------|--------|
| `OIDC_PUBLIC_ISSUER_URL` | *(omitir — derivada de `OHIF_VIEWER_URL` no portal)* |
| `OIDC_ISSUER_URL` | `http://auth:8080/auth/realms/lex-pacs` |
| `KEYCLOAK_HTTP_RELATIVE_PATH` | `/auth` |

**Dica Coolify:** defina cada variável **no compose** (`${NOME}`) e preencha o valor na UI. Se usar remapeamento (`OHIF_VIEWER_URL=${SERVICE_FQDN_GATEWAY}`), desative **Inject** para essa variável na UI.

---

## 3. Deploy

1. **Deploy** no Coolify
2. Aguarde healthchecks (auth ~1–2 min na 1ª vez)
3. Acesse `https://pacs.hospital.com/clinica/login`
4. Login OIDC ou bootstrap local (se habilitado)

### Verificação pós-deploy

```bash
curl -fsS https://pacs.hospital.com/clinica/login | head
curl -fsS https://pacs.hospital.com/auth/realms/lex-pacs/.well-known/openid-configuration | head
```

No servidor (SSH):

```bash
docker compose -f docker-compose.coolify.yml ps
```

---

## 4. Auth clínica

### Produção (recomendado)

```env
OIDC_ENABLED=true
CLINICAL_LOCAL_AUTH_ENABLED=false
```

Usuários de demo importados no realm (altere senhas no admin SSO):

| Usuário | Grupo | Senha inicial |
|---------|-------|---------------|
| `radiologista` | radiologista | `lexrad2024` |
| `tecnico` | tecnico | `lextec2024` |
| `admin` | admin | `lexadmin2024` |

Admin SSO: `https://pacs.hospital.com/auth/admin` (usuário `KEYCLOAK_ADMIN`).

### Fallback htpasswd (emergência / dev)

```env
CLINICAL_LOCAL_AUTH_ENABLED=true
CLINICAL_BOOTSTRAP_USER=clinica
CLINICAL_BOOTSTRAP_PASSWORD=senha-forte
```

O portal cria `/etc/lex-pacs/htpasswd` no volume `clinical-htpasswd` na primeira subida.

---

## 5. DICOM (modalidades)

Porta **4242** exposta via `DICOM_PORT` (padrão `4242`). No firewall:

- Liberar **4242/TCP** apenas para IPs das modalidades
- **Não** expor API HTTP do server (8042) — omitido no compose Coolify

---

## 6. Volumes persistentes

Coolify mantém estes volumes entre redeploys:

| Volume | Dados |
|--------|-------|
| `database-data` | Índice + MWL SQL |
| `server-data` | Imagens DICOM |
| `lex-reports` | Laudos |
| `lex-audit` | Auditoria |
| `clinical-htpasswd` | Credenciais locais (se usadas) |
| `auth-realm-import` | Realm OIDC renderizado |

Backup: ver [BACKUP.md](./BACKUP.md). Job automático com `docker.sock` **não** está no compose Coolify — use backup manual ou cron no host.

---

## 7. Atualizações (CI/CD)

1. Push no GitHub (`main`)
2. GitHub Actions chama o webhook do Coolify (ver [DEPLOY-GITHUB-COOLIFY.md](./DEPLOY-GITHUB-COOLIFY.md))
3. Coolify rebuilda o stack; imagens `web-viewer` e `portal` usam `LEX_PACS_VERSION`
4. Smoke local antes: `./ohif-viewer/scripts/smoke-test.sh`

Secrets no GitHub: `COOLIFY_WEBHOOK_URL` (obrigatório), `COOLIFY_TOKEN` (opcional).

Rollback: redeploy de commit anterior no Coolify (volumes intactos) ou `git revert` + push na `main`.

---

## 8. Troubleshooting

| Sintoma | Causa provável | Ação |
|---------|----------------|------|
| `server` unhealthy / `Error` em ~2–3s | Healthcheck HTTP antes do Orthanc subir, `orthanc.json` inválido no volume ou crash TLS/SSL | Imagem `lex-pacs/orthanc` valida JSON (`jq`), restaura template e usa healthcheck por PID; `docker logs server --tail 80`; último recurso: apagar volume `server-config` |
| `gateway` mount `gateway.conf` — not a directory | Bind mount antigo: Docker criou pasta no host em `/data/coolify/.../gateway.conf` | A partir de `lex-pacs/gateway` a config vai na imagem (sem bind mount); redeploy; opcional: `rm -rf /data/coolify/applications/<uuid>/ohif-viewer/nginx/gateway.conf` no host |
| `backup` — `/scripts/backup-scheduler.sh: not found` | Bind mount `./ohif-viewer/scripts` ausente no host Coolify | Imagem `lex-pacs/backup` embute scripts; redeploy |
| `server` — `password authentication failed for user "orthanc"` | Volume `database-data` criado com outra `POSTGRES_PASSWORD`; sync antigo usava TCP e não conseguia `ALTER USER` | No Coolify: valor **só a senha** (sem aspas); **Terminal** no container `database`: `psql -U orthanc -d orthanc -c "ALTER USER orthanc WITH PASSWORD 'sua-senha';"` (sem `-h`); **Redeploy**; ou apagar volume `database-data` (perde índice SQL/MWL, não os arquivos DICOM em `server-data`) |
| `server` — `missing "=" after "POSTGRES_PASSWORD"` | `POSTGRES_PASSWORD` com aspas ou `POSTGRES_PASSWORD=senha` no **valor** da variável; ou `ConnectionUri` inválido no volume | No Coolify: valor **só a senha** (sem aspas, sem prefixo); apagar volume `server-config` se persistir após redeploy |
| `auth-realm-init` — realm em `localhost:3000` | `OHIF_VIEWER_URL` errada | Definir `OHIF_VIEWER_URL=https://seu-dominio` (igual ao domínio do `gateway`) |
| Deploy falha em `cat .../Dockerfile` (exit 255) | Container helper do Coolify caiu (disco/memória) ou variável de ambiente com aspas quebra o shell | Redeploy; no servidor `df -h` e `docker system df`; revisar env vars com `'`, `"` ou `;`; não é erro do código do repositório |
| Deploy falha ao gravar `docker-compose.coolify.yml` (exit 255, sem stderr) | Falha transitória do helper Coolify ou sessão SSH (`mux_client_request_session: Session open refused by peer`) | Aguardar 1–2 min e **Redeploy**; se persistir: reiniciar Docker no SRV ou limpar `docker system prune` (cuidado); não alterar código |
| `COOLIFY_BRANCH` com valor `"main"` (aspas duplas) | Variável `COOLIFY_BRANCH` definida manualmente no Coolify — o painel já injeta essa variável | **Remover** `COOLIFY_BRANCH` das variáveis de ambiente do recurso; deixar só o branch na configuração Git |
| `database-password-sync` exit 2 | Sidecar antigo não acessava o socket Unix do Postgres | Removido: sync embutido na imagem `lex-pacs/database`; healthcheck aguarda `.lex-password-synced` |
| `database` / init SQL ausente no host | Bind mounts `./ohif-viewer/postgres/*` no host Coolify | Imagem `lex-pacs/database` embute init e sync; redeploy após pull |
| `auth-realm-init` exit 1 | `OHIF_VIEWER_URL` ausente ou volume `/output` | Ver `docker logs` do container init; conferir `OHIF_VIEWER_URL` no Coolify |
| OIDC redirect errado | `OHIF_VIEWER_URL` incorreta | Conferir URL exata com HTTPS, sem barra final |
| Auth 502 em `/auth/` | Realm ainda importando | Aguardar healthcheck; ver logs `auth` |
| Login 401 após OIDC | `OIDC_CLIENT_SECRET` divergente | Igualar secret no Coolify e realm |
| Cookie não persiste | `COOKIE_SECURE=true` sem HTTPS | Ativar TLS no Coolify |
| Modalidade não envia | Firewall 4242 | Abrir porta para IP da modalidade |
| Modal "LEX PACS / request failed" na worklist | Orthanc (`server`) indisponível — gateway devolve **502** em `/dicom-web` | `curl -b cookies.txt https://seu-dominio/clinica-api/health` → `"storage": false`; ver logs do container `server`; apagar volume `server-config` se `orthanc.json` inválido; conferir `POSTGRES_PASSWORD` |
| HTTP 503 / `HostSNI("${lex_pacs_domain:-localhost}")` inválido | Coolify com `is_container_label_escape_enabled=true` transforma `${LEX_PACS_DOMAIN}` em literal nas labels Traefik | No recurso Coolify: **desligar** escape de labels e definir `LEX_PACS_DOMAIN` (= FQDN do gateway, sem `https://`); redeploy |
| Orthanc externo: portal ainda tenta MWL/HL7/config | `ORTHANC_EXTERNAL_READONLY` omitida ou `false` | Definir `ORTHANC_URL` (ex. `http://172.21.31.198:8042`), usuário de leitura e `ORTHANC_EXTERNAL_READONLY=true`; o compose respeita a env (default `false`) |
| `OIDC_PUBLIC_ISSUER_URL` vazia / login Keycloak quebra | Variável definida como `''` no Coolify (legado) | **Remover** `OIDC_PUBLIC_ISSUER_URL` das env vars — não está mais no compose; o portal deriva de `OHIF_VIEWER_URL`; `/clinica-api/auth/clinical/config` deve mostrar `issuer` preenchido |

Logs:

```bash
docker logs lex-pacs-gateway-1 --tail 100
docker logs lex-pacs-patient-portal-1 --tail 100
docker logs auth --tail 100
```

---

## 9. Desenvolvimento local (mesmo compose)

```bash
cp .env.coolify.example .env.coolify
# Ajuste para http://localhost:3000 (sem HTTPS)
docker compose -f docker-compose.coolify.yml \
  -f docker-compose.coolify.local.yml \
  --env-file .env.coolify up -d --build
```

Keycloak local: `http://localhost:3000/auth/` (via gateway).

### Nginx no host (Ubuntu) — porta 80

Se o servidor já tem **nginx na porta 80** (página padrão / 404), o gateway Docker costuma estar só em `:3000`. Use o proxy do host:

```bash
sudo cp ohif-viewer/nginx/host-reverse-proxy.conf /etc/nginx/sites-available/lex-pacs
sudo rm -f /etc/nginx/sites-enabled/default
sudo ln -sf /etc/nginx/sites-available/lex-pacs /etc/nginx/sites-enabled/lex-pacs
sudo nginx -t && sudo systemctl reload nginx
```

Depois acesse `http://localhost/clinica/login` (porta 80). No **Coolify**, não use este arquivo — o Traefik já encaminha ao `gateway`.

---

## O que ainda falta para go-live no Coolify

| Item | Status |
|------|--------|
| Compose + um domínio + auth interno | Feito |
| Push GitHub + tag release | Pendente (auth git) |
| Deploy real no Coolify + smoke remoto | Pendente |
| Backup automático no host (sem `docker.sock`) | Pendente — ver [BACKUP.md](./BACKUP.md) |
| Auth `start` + Postgres dedicado (vs `start-dev`) | Recomendado pós-MVP |
| Trocar senhas demo do realm | Obrigatório antes de produção |

---

## Referências

- [TLS-E-DOMINIO.md](./TLS-E-DOMINIO.md)
- [BACKUP.md](./BACKUP.md)
- [UPGRADE.md](./UPGRADE.md)
- [MANUAL-LEX-PACS.md](./MANUAL-LEX-PACS.md)
- [Coolify — Docker Compose](https://coolify.io/docs/knowledge-base/docker/compose)
