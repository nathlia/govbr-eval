# Nota sobre o histórico (2026-12-13)

Em 13/12/2026 o histórico deste repositório foi reescrito para retirar a aplicação PNIP, que é de
terceiros e não é distribuída aqui. Em todos os commits saíram as pastas `pnip*` das cópias de site
(o build da aplicação, que também trazia três credenciais de terceiros). Nenhum outro arquivo mudou.
Autores, datas e mensagens dos commits são os originais.

O que isso muda:

- **Identificadores de commit.** Todo commit recebeu um identificador novo.
  `mapa-de-commits-2026-12-13.txt` lista, para cada identificador antigo, o novo. Os identificadores
  citados em mensagens de commit, manifestos e registros de execução são os antigos.
- **Cópias de site.** Os manifestos (`site-manifest.json`) continuam listando os arquivos das pastas
  retiradas, com as somas sha256 originais. As identidades de site calculadas a partir deles
  referem-se ao conjunto original. Os scripts de conferência acusam os arquivos ausentes.
- **Reprodução.** As auditorias das páginas de vistorias e de processos não podem ser refeitas a
  partir deste repositório. Relatórios, julgamentos, tabelas e capturas dessas páginas continuam aqui.

O histórico original está preservado em cópia privada da autora.
