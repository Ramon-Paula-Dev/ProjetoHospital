# Gestão hospitalar

Projeto acadêmico em equipe. A interface em React organiza o acesso de pacientes, funcionários e administradores. A API Express usa MySQL e atende fluxos de cadastro, gestão de salas e alocação de leitos.

## Executar em ambiente de desenvolvimento

Use Node.js 22.12+ e uma instância MySQL com o esquema do projeto e dados fictícios. A API não cria o esquema automaticamente. A partir da raiz, execute no primeiro terminal:

```sh
cd src/Back
npm install
cp .env.example .env
```

Preencha o arquivo local com os dados da instância de desenvolvimento. Gere um segredo JWT exclusivo com `openssl rand -hex 32`. Não reutilize valores de outras instalações. Para iniciar a API na porta 3001:

```sh
node --env-file=.env server.js
```

Em outro terminal, a partir da raiz:

```sh
npm install
npm run dev
```

Abra o endereço mostrado pelo Vite. Para verificar o frontend, use `npm run lint` e `npm run build`. O script de testes do backend ainda é um marcador.

## Roteiro de demonstração

Com uma conta administrativa de teste, abra o cadastro de salas, registre uma sala fictícia e confira a listagem após recarregar. Use somente dados sintéticos.

[Componente de cadastro de salas](src/Front/components/ConteudosDashBoard/CadastroDeSalas.jsx) · [API](src/Back/server.js)

## Arquitetura e estado

- [Frontend React](src/Front)
- [Backend Express](src/Back)
- MySQL, autenticação JWT e fluxos de agendamento, cadastro e alocação.

Este é um protótipo acadêmico. Mantenha a aplicação exclusivamente em ambiente local e com dados sintéticos até que a autenticação, as permissões, a inicialização das contas e os testes de segurança tenham sido revisados. Não utilize dados de pacientes reais.
