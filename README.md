# Gestão de Frota

Sistema que desenvolvi para o setor de frota da DIME Distribuidora, onde trabalho como jovem aprendiz.

Este repositório tem a **versão de demonstração**. Empresa, pessoas, placas e valores são fictícios, e o banco de dados foi trocado por um banco simulado que roda no navegador. O sistema real roda internamente e não é público.

**Testar a demo:** https://portfolio-luizdias.vercel.app/frota/ (aceita qualquer usuário e senha)

## Por que fiz

Quando entrei na frota, em abril de 2026, cada controle tinha sua planilha: veículos, motoristas, multas, manutenções, troca de óleo e tacógrafos. Para saber o que estava para vencer, alguém tinha que conferir planilha por planilha. O histórico de um caminhão ficava espalhado em vários arquivos.

## O que o sistema faz

- Um módulo para cada controle: veículos, motoristas, multas e pontuação, manutenções, troca de óleo, tacógrafos e produção diária da oficina
- Alertas de vencimento de óleo, tacógrafo e prazos de multa
- Histórico de cada veículo reunido em uma tela
- Checklist de chegada com vídeo da volta no caminhão, que funciona sem internet e envia os registros quando a conexão volta
- Sinistros, avarias e ocorrências com fotos, vídeos e PDFs anexados
- Consumo médio (km/L) por veículo e por motorista, calculado a partir do relatório mensal de abastecimento
- Relatórios em PDF e Excel, lixeira com restauração e registro de quem criou, alterou ou excluiu cada informação

## Situação

Em uso no setor e ainda recebendo melhorias. O registro mais antigo é de junho de 2026. Os dados antigos das planilhas e dos formulários em PDF foram migrados para o sistema.

Fui responsável pelo levantamento com o setor, pela definição dos fluxos, pelo desenvolvimento e pela manutenção.

## Tecnologias

HTML, CSS e JavaScript (sem framework) · Supabase (PostgreSQL, Storage, Auth) · jsPDF · Chart.js · SheetJS · IndexedDB e MediaRecorder no checklist

## Sobre a demonstração

- O banco simulado fica em `demo/supabase-mock.js`. Dá para cadastrar, editar e excluir à vontade, e as alterações ficam salvas só no seu navegador.
- O botão **Restaurar dados**, no selo "DEMO", volta tudo ao estado inicial.
- As fotos, os vídeos e os PDFs são ilustrações feitas para a apresentação.

## Rodar localmente

É um site estático, sem etapa de build. Basta servir a pasta:

```bash
npx serve .
```

---

Outros projetos e contato: [portfolio-luizdias.vercel.app](https://portfolio-luizdias.vercel.app)
