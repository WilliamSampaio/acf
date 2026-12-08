# Bíblia ACF em HTML e JSON

> [!IMPORTANT]
> **Este repositório foi arquivado e não recebe mais atualizações.** Use as versões atuais, com textos
> corrigidos, testes e download em `.zip`:
>
> - 📖 **[Bíblia Almeida Corrigida Fiel (ACF)](https://github.com/WilliamSampaio/pt-BR_ACF)**
> - 📖 **[Bíblia King James Fiel 1611 (BKJ 1611)](https://github.com/WilliamSampaio/pt-BR_BKJ1611)**

> *Não se aparte da tua boca o livro desta lei; antes medita nele dia e noite, para que tenhas cuidado de fazer conforme a tudo quanto nele está escrito; porque então farás prosperar o teu caminho, e serás bem-sucedido. Não to mandei eu? Esforça-te, e tem bom ânimo; não temas, nem te espantes; porque o Senhor teu Deus é contigo, por onde quer que andares.*
>
> Josué 1:8-9

## Se você usa os arquivos daqui

Os dados são de 2023 e têm erros já corrigidos na versão atual: 1 Reis 19:11-12 e 2 Crônicas 5:13 estão
com texto faltando.

Para migrar, observe as diferenças de formato:

| | Aqui | Versão atual |
|---|---|---|
| Arquivo de João 3 | `acf-json/nt_book-4_chapter-3.json` | `data/43_3.json` |
| Ordem dos livros | Mateus é o 1 e Gênesis, o 28 | Gênesis é o 01 e Apocalipse, o 66 |
| Versículos | `[{"1": "texto"}, ...]` | `["texto", ...]` |
| HTML dos capítulos | pasta `acf-html` | não tem |

O texto foi obtido da [Bíblia ACF on-line](https://biblias.com.br/acf-online) da
[Sociedade Bíblica Trinitariana do Brasil](https://biblias.com.br/).
