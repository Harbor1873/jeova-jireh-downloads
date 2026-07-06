# Jeová Jireh · Mordomia Cristã — Downloads

Este repositório hospeda **apenas os APKs oficiais** do app Jeová Jireh · Mordomia Cristã, para instalação em Android por fora da Play Store.

O código-fonte do app é privado. Este espaço serve só para distribuição pública dos binários.

---

## Baixar

**Página oficial (recomendado):** https://mordomia-jeova-jireh.vercel.app/download

Ou vá direto para a última versão em [Releases](../../releases/latest) e baixe o `.apk` anexado.

---

## Instalar no Android

1. Toque no `.apk` baixado.
2. O Android vai pedir permissão para instalar apps de fontes desconhecidas para o navegador (ou gerenciador de arquivos que você usou). Autorize.
3. Se o Play Protect exibir "app não verificado", toque em **Instalar mesmo assim** — é o aviso padrão para qualquer APK fora da Play Store, não indica problema.
4. O app aparece como **Jeová Jireh** no drawer.

Requisitos: Android 5.0 (Lollipop) ou superior.

---

## Verificação (opcional)

Cada release lista o `SHA-256` do APK ao lado do arquivo. Para conferir localmente antes de instalar:

```bash
# Windows (PowerShell)
Get-FileHash -Algorithm SHA256 .\Mordomia.Jeova.apk

# Linux / macOS
shasum -a 256 Mordomia.Jeova.apk
```

O hash deve bater exatamente com o publicado na release. Se não bater, **não instale** — baixe de novo ou reporte.

---

## O que este app é

- Aplicativo pessoal e comunitário de gestão financeira sob a ótica da mordomia cristã.
- **Gratuito para todos.** Não há compra dentro do app, não há recurso pago.
- Contribuições voluntárias (semeadura) são aceitas em https://mordomia-jeova-jireh.vercel.app/semeadura mas **não desbloqueiam nada** — o app é o mesmo para quem contribui e quem não contribui.

## O que este app NÃO faz

- Não coleta dados para venda ou marketing.
- Não envia notificações push (por enquanto).
- Não requer permissões sensíveis (câmera, contatos, localização) — apenas armazenamento local do próprio dispositivo.

Detalhes completos: [Política de Privacidade](https://mordomia-jeova-jireh.vercel.app/privacidade).

---

## Assinatura

Os APKs neste repositório são todos assinados com a mesma chave de release. Se você já tem uma versão anterior instalada, atualizações apenas substituem o app existente. Se o Android acusar "app com assinatura diferente" ao instalar, o APK foi adulterado por terceiro — desinstale o atual e reporte.

---

## Contato

Dúvidas, bugs ou sugestões: abra uma [issue](../../issues) neste repositório.
