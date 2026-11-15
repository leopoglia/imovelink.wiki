```mermaid
flowchart TB
    corretor["Corretor<br/>[Pessoa]<br/>Cadastra imóveis e busca opções<br/>para os clientes"]
    gestor["Gestor<br/>[Pessoa]<br/>Administra a imobiliária e as<br/>fontes externas de anúncios"]
    visitante["Visitante<br/>[Pessoa]<br/>Vê a vitrine pública e deixa<br/>um contato"]

    imovelink["Imovelink<br/>[Sistema de software]<br/>Gestão de imóveis, busca em linguagem<br/>natural, vitrine pública e agregação<br/>de anúncios de outros sites"]

    gemini["Google Gemini<br/>[Sistema externo]<br/>Interpreta o texto da busca e propõe<br/>como ler a listagem de um site"]
    sites["Sites de imobiliárias<br/>[Sistema externo]<br/>Publicam os anúncios que o<br/>Imovelink indexa e linka"]

    corretor -->|"Gerencia imóveis e busca<br/>[HTTPS]"| imovelink
    gestor -->|"Configura a imobiliária e<br/>cadastra fontes [HTTPS]"| imovelink
    visitante -->|"Consulta a vitrine e envia<br/>contato [HTTPS]"| imovelink
    imovelink -->|"Envia texto, recebe critérios<br/>estruturados [HTTPS/JSON]"| gemini
    imovelink -->|"Lê robots.txt e listagens<br/>[HTTPS/HTML]"| sites

    classDef pessoa fill:#08427b,stroke:#052e56,color:#ffffff
    classDef sistema fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef externo fill:#8a8a8a,stroke:#5f5f5f,color:#ffffff
    class corretor,gestor,visitante pessoa
    class imovelink sistema
    class gemini,sites externo
```

```mermaid
flowchart TB
    usuario["<b>Corretor ou gestor</b><br/>[Pessoa]"]
    visitante["<b>Visitante</b><br/>[Pessoa]"]

    subgraph imovelink["Imovelink [Sistema de software]"]
        web["<b>Interface web</b><br/>[Contêiner: React 19, TanStack Query, Zustand]<br/>Telas do portal e formulário da vitrine,<br/>executadas no navegador"]
        app["<b>Aplicação servidor</b><br/>[Contêiner: Next.js 15 em Node.js 22]<br/>Renderiza as páginas, expõe as APIs,<br/>aplica regras de negócio e permissões"]
        banco[("<b>Banco de dados</b><br/>[Contêiner: PostgreSQL]<br/>Imobiliárias, usuários, sessões, imóveis,<br/>auditoria, contatos e anúncios externos")]
        prometheus["<b>Prometheus</b><br/>[Contêiner: Prometheus]<br/>Coleta métricas a cada 15 s e<br/>avalia as regras de alerta"]
    end

    gemini["<b>Google Gemini</b><br/>[Sistema externo]"]
    sites["<b>Sites de imobiliárias</b><br/>[Sistema externo]"]

    usuario -->|"Usa [HTTPS]"| web
    visitante -->|"Usa [HTTPS]"| web
    web -->|"Chama as APIs<br/>[JSON/HTTPS, cookie de sessão]"| app
    app -->|"Entrega páginas renderizadas<br/>[HTML]"| web
    app -->|"Lê e grava<br/>[SQL parametrizado, TLS]"| banco
    prometheus -->|"Coleta /api/metrics<br/>[HTTP]"| app
    app -->|"Interpretação e descoberta<br/>[HTTPS/JSON]"| gemini
    app -->|"robots.txt e listagens<br/>[HTTPS/HTML]"| sites

```
