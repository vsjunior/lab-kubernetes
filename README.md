# Descompilando o Kubernetes

Este repositório contém materiais e exemplos para o laboratório "Descompilando o Kubernetes". O objetivo é explorar os componentes internos do Kubernetes e entender como eles funcionam em conjunto para gerenciar aplicações em contêineres.

## Conteúdo do Laboratório

Neste laboratório, você encontrará:

*   **`cluster.yaml`**: Configuração para criar um cluster Kubernetes local usando `kind`.
*   **`day-1.txt`, `day-2.txt`**: Notas ou scripts relacionados aos dias 1 e 2 do treinamento/laboratório.
*   **`pod.yaml`**: Exemplo básico de definição de um Pod.
*   **`pod2containers.yaml`**: Exemplo de um Pod com múltiplos contêineres.
*   **`pod-emptydir.yaml`**: Exemplo de um Pod utilizando um volume `emptyDir`.
*   **`podlimitado.yaml`**: Exemplo de um Pod com limites de recursos (CPU e memória).
*   **`cluster-criado-3-nos-e-1-pod-rodando-nginx-com-svc-nodeport.txt`**: Descrição ou script para um cluster com 3 nós e um Pod Nginx exposto via NodePort.
*   **`como aprender kubernetes deploy cicd cluster na aws.txt`**: Notas ou guia sobre como aprender Kubernetes, deploy, CI/CD e clusters na AWS.

## Pré-requisitos

Para seguir este laboratório, você precisará ter as seguintes ferramentas instaladas:

*   **Docker**: Para executar os nós do cluster `kind`.
*   **kind (Kubernetes in Docker)**: Para criar clusters Kubernetes locais.
*   **kubectl**: A ferramenta de linha de comando para interagir com clusters Kubernetes.

## Configuração do Ambiente

1.  **Instale os pré-requisitos**: Certifique-se de que Docker, `kind` e `kubectl` estão instalados e configurados corretamente em sua máquina.

2.  **Crie o cluster Kubernetes**:
    Utilize o arquivo `cluster.yaml` para provisionar um cluster `kind` com a configuração desejada.

    ```bash
    kind create cluster --config cluster.yaml
    ```

3.  **Verifique o status do cluster**:
    Confirme se o cluster foi criado e os nós estão prontos.

    ```bash
    kubectl get nodes
    ```

## Como Usar

Explore os arquivos `.yaml` fornecidos para entender e implantar diferentes recursos do Kubernetes.

1.  **Implantar um Pod básico**:

    ```bash
    kubectl apply -f pod.yaml
    kubectl get pods
    ```

2.  **Implantar um Pod com múltiplos contêineres**:

    ```bash
    kubectl apply -f pod2containers.yaml
    kubectl get pods
    kubectl logs <nome-do-pod> -c <nome-do-container>
    ```

3.  **Implantar um Pod com limites de recursos**:

    ```bash
    kubectl apply -f podlimitado.yaml
    kubectl get pods
    kubectl describe pod <nome-do-pod> | grep -A 5 "Limits"
    ```

## Contribuição

Sinta-se à vontade para contribuir com melhorias, correções ou novos exemplos.

## Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.
