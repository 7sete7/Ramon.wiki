# 📘 Diretriz – Uso de Funções na Konecty

Na Konecty, **o uso de funções não é opcional — é esperado**.\
Funções são a unidade fundamental de organização e clareza no código.\
Elas devem ser usadas de forma **generosa** para separar responsabilidades, melhorar a legibilidade, facilitar testes e permitir reuso.

---

## 🎯 Princípios

1. **Separe o código por domínio**

   * Cada função deve ter um propósito claro dentro de um contexto (ex.: `estoque`, `faturamento`, `relatorios`).
   * Mantenha a lógica relacionada agrupada e encapsulada dentro de funções específicas.

2. **Extraia sempre que possível**

   * Sempre que identificar um bloco de código que executa uma tarefa única e coesa, extraia-o para uma função.
   * Evite blocos grandes no corpo de métodos, controllers ou serviços.

3. **Uma função, uma responsabilidade**

   * Funções devem executar **apenas uma ação lógica**.
   * Se uma função está fazendo múltiplas coisas, divida em funções menores.

4. **Nomeação descritiva**

   * O nome deve deixar claro **o que a função faz** — sem ambiguidades.
   * Prefira nomes verbais (ex.: `calcularTotalPedido`) ou claros (ex.: `buscarClientesAtivos`).

---

## 📂 Exemplo – Separação por Domínio

**❌ Errado:**

```python
        temp_dir = current_dir / ".temp_templates"
        if temp_dir.exists():
            shutil.rmtree(temp_dir)

        console.print("[blue]Cloning templates repository...[/blue]")
        subprocess.run(
            ["git", "clone", REPO_URL, str(temp_dir)],
            capture_output=True,
            text=True,
            check=True,
        )

        # Look for the specific stack template
        stack_template_dir = temp_dir / "projects" / stack.lower()
        if not stack_template_dir.exists():
            console.print(
                f"[red]Template for stack '{stack_template_dir}' not found in repository[/red]"
            )
            raise typer.Exit(1)

        # Copy template to project directory
        console.print(f"[blue]Copying {stack} template...[/blue]")
        shutil.copytree(stack_template_dir, project_dir)

        # Remove .git directory from template if it exists
        template_git_dir = project_dir / ".git"
        if template_git_dir.exists():
            shutil.rmtree(template_git_dir)

        # Initialize git repository in the new project
        console.print("[blue]Initializing git repository...[/blue]")
        subprocess.run(["git", "init"], cwd=project_dir, check=True)

        shutil.rmtree(temp_dir)

        console.print(
            f"[green]Project '{name}' created successfully in {project_dir}[/green]"
        )

```

**✅ Certo:**
> Veja como funções bem nomeadas dispensam comentários explicativos, além de deixar o fluxo mais claro de acompanhar.
```python
    temp_dir = clone_repo(current_dir)

    init_template(temp_dir, stack, project_dir)

    setup_git(project_dir)

    shutil.rmtree(temp_dir)

    console.print(f"[green]Project '{name}' created successfully in {project_dir}[/green]")
```

---

## ✅ Benefícios diretos

* **Legibilidade** – Facilita a leitura e compreensão, pois cada função é pequena e específica.
* **Reuso** – Permite utilizar a mesma lógica em diferentes partes do sistema sem duplicação.
* **Testabilidade** – Funções isoladas são mais fáceis de testar e validar.
* **Manutenção** – Alterar uma regra de negócio se torna mais seguro e localizado.
* **Evolução do código** – Adicionar novas funcionalidades é mais simples quando o código está modularizado.

