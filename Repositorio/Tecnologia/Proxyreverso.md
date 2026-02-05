Um **proxy reverso** é um servidor que fica entre os clientes (como navegadores web) e os servidores web. Ele recebe as solicitações dos clientes e as encaminha para os servidores apropriados. Aqui estão alguns pontos-chave sobre o conceito e a arquitetura de um proxy reverso:
Referencia: [O que é um proxy reverso? | Servidores proxy explicados | Cloudflare](https://www.cloudflare.com/pt-br/learning/cdn/glossary/reverse-proxy/)
### Conceito de Proxy Reverso

- [**Intermediário**: Atua como um intermediário, mascarando a identidade dos servidores backend e fornecendo uma camada adicional de segurança e escalabilidade](https://www.cloudflare.com/pt-br/learning/cdn/glossary/reverse-proxy/)[1](https://www.cloudflare.com/pt-br/learning/cdn/glossary/reverse-proxy/).
- [**Segurança**: Pode oferecer uma camada adicional de defesa, isolando os servidores backend e protegendo-os contra ataques](https://pt.wikipedia.org/wiki/Proxy_reverso)[2](https://pt.wikipedia.org/wiki/Proxy_reverso).
- [**Desempenho**: Pode melhorar o desempenho ao distribuir a carga entre vários servidores e armazenar em cache conteúdos estáticos](https://pt.wikipedia.org/wiki/Proxy_reverso)[2](https://pt.wikipedia.org/wiki/Proxy_reverso).

### Arquitetura de Proxy Reverso

1. **Cliente**: O usuário que faz a solicitação (por exemplo, um navegador web).
2. **Proxy Reverso**: Recebe a solicitação do cliente e decide para qual servidor backend encaminhar a solicitação.
3. **Servidores Backend**: Servidores que processam as solicitações e retornam as respostas ao proxy reverso.
4. [**Balanceamento de Carga**: O proxy reverso pode distribuir as solicitações entre vários servidores backend para otimizar o uso de recursos e melhorar a resposta](https://pt.wikipedia.org/wiki/Proxy_reverso)[2](https://pt.wikipedia.org/wiki/Proxy_reverso).
5. [**Cache**: Pode armazenar em cache conteúdos estáticos para reduzir a carga nos servidores backend e acelerar o tempo de resposta](https://pt.wikipedia.org/wiki/Proxy_reverso)[2](https://pt.wikipedia.org/wiki/Proxy_reverso).

### Benefícios

- **Segurança**: Protege os servidores backend contra ataques diretos.
- **Desempenho**: Melhora o tempo de resposta e a eficiência do sistema.
- [**Escalabilidade**: Facilita a adição de novos servidores backend conforme necessário](https://www.cloudflare.com/pt-br/learning/cdn/glossary/reverse-proxy/)