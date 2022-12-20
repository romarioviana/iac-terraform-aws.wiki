```
 - hosts: terraform_ansible
  tasks:
  - name: criando arquivo index
    copy:
      dest: /home/ubuntu/index.html
      content: <h1>Hello wold!</h1></br></br><h2>Feito com ansible!!!</h2></br></br><h2>Muito legal!!!</h2>

  - name: criando servidor http
    shell:  "nohup busybox httpd -f -p 8080 &"

  - name: Instalando Python3 e virtualenv
    # Para fazer atualização de packages
    apt:
      # Instalação dos packages
      pkg:
      - python3
      - virtualenv
      # para fazer a atualização dos repositórios do gerenciador de packages
      update-cache: yes
    # para executar a tarfa como superusuario sudo
    become: yes

  - name: Ligando Virtualenv e instalando dependencias com pip (Django e Django rest)
    # tarefa do tipo pip. PIP package-management system written in Python
    pip:
      # Ligar virtualenv
      virtualenv: /home/ubuntu/tcc/venv
      # Instalar os packages Django e Django rest
      name:
        - django
        - djangorestframework

  - name: Iniciando Projeto  Django
    shell: '. /home/ubuntu/tcc/venv/bin/activate; django-admin startproject setup /home/ubuntu/tcc/'
    ignore_errors: yes

  - name: Alterando o host do settings
    # Para alterar uma linha em um arquivo
    lineinfile:
      path: /home/ubuntu/tcc/setup/settings.py
      # Expressão a ser alterada
      regexp: 'ALLOWED_HOSTS'
      # Novo valor
      line:   'ALLOWED_HOSTS = ["*"]'
      # senão achar a regexp não irá alterar o arquivo.
      backrefs: yes
```