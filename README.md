# Patas que Transformam — Vannia Ferreira

Site institucional estático para uma iniciativa independente de proteção animal.

## Arquivos
- `index.html`: site completo (HTML, CSS e JavaScript no mesmo arquivo).
- `favicon.svg`: ícone da página.

## Antes de publicar
1. Abra `index.html` no VS Code.
2. No final do arquivo, localize `const CONFIG`.
3. Preencha `contactEmail` ou `whatsapp` com um contato real.
   - WhatsApp: somente números, incluindo código do país e DDD. Exemplo de formato: `5585999999999`.
4. Revise os textos de exemplo na seção "Acompanhe as ações". Apague ou substitua os exemplos; não divulgue como se fossem campanhas realizadas.
5. Não publique chave PIX, endereço residencial, documentos ou dados pessoais sem avaliar os riscos. Identifique claramente quem recebe e como os recursos serão usados.
6. Atualize campanhas e resultados diretamente no HTML. Este primeiro modelo não possui painel administrativo nem banco de dados.

## Testar no computador
Dê dois cliques em `index.html` para abrir no navegador. Não precisa instalar nada.

## Publicar gratuitamente
Você pode enviar os arquivos para um repositório GitHub e conectar o repositório à Vercel (plano gratuito, sujeito aos limites vigentes). Como é um site estático, não precisa de servidor, banco de dados ou instalação de dependências.

Depois, na Vercel:
1. Importe o repositório.
2. Framework Preset: `Other`.
3. Build Command: deixe vazio.
4. Output Directory: `.` (raiz).
5. Faça o deploy.

## Configurar animais.evagos.com.br
Na Vercel, adicione `animais.evagos.com.br` em Project Settings → Domains. A Vercel mostrará o registro DNS necessário. No Registro.br, crie somente o registro solicitado para o subdomínio. Não altere os registros do domínio principal nem os usados pelo Nova Centauri. Aguarde a propagação e a validação da Vercel.

## Atualizar o conteúdo
Edite os textos em `index.html`, salve, faça commit e push para o GitHub. Se a Vercel estiver conectada ao repositório, ela publicará a atualização automaticamente.

## Observação
O site apresenta a iniciativa como independente e não afirma que seja ONG formalizada. Inclua apenas campanhas, números, fotos e resultados reais, com autorização das pessoas envolvidas.
