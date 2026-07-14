# Validador de Atendimento WhatsApp

Aplicativo Streamlit para registrar testes de automações de atendimento, marcar conformidade e gerar relatório em CSV.

## Acesso

O app lê o usuário e a senha inicial pelos secrets do Streamlit:

```toml
APP_USERNAME = "Valenet"
APP_PASSWORD = "Valenet2026"
APP_PASSWORD_VERSION = "2026-07-14"
```

A senha inicial é provisória. No primeiro acesso, o app exige a troca e passa a validar a nova senha por hash salvo em `.streamlit_runtime/auth.json`.

Se ninguém conseguir acessar porque a senha alterada foi esquecida, troque `APP_PASSWORD`
para uma nova senha provisória e também altere `APP_PASSWORD_VERSION` nos secrets do
Streamlit Cloud. O app vai aceitar a nova senha provisória uma vez e exigir a troca.

O arquivo local `.streamlit/secrets.toml` não deve ser enviado ao GitHub.

## Rodar localmente

```powershell
python -m streamlit run streamlit_app.py
```

## Publicar no Streamlit Community Cloud

1. Suba este projeto para o GitHub.
2. Acesse `https://share.streamlit.io`.
3. Escolha o repositório e o arquivo `streamlit_app.py`.
4. Em `Advanced settings`, adicione os secrets acima.
5. Clique em `Deploy`.
