# ProjetoAngular21

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 21.0.4.

## Development server

To start a local development server, run:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Building

To build the project run:

```bash
ng build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Running unit tests

To execute unit tests with the [Vitest](https://vitest.dev/) test runner, use the following command:

```bash
ng test
```

## Running end-to-end tests

For end-to-end (e2e) testing, run:

```bash
ng e2e
```

Angular CLI does not come with an end-to-end testing framework by default. You can choose one that suits your needs.

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.

==============================================================================================================

{ path: '', redirectTo: 'painel-principal', pathMatch: 'full' },
  { path: 'painel-principal', component: PainelPrincipal },
  { path: 'cadastro-tarefas', component: CadastroTarefas },
    { path: 'consulta-tarefas', component: ConsultaTarefas  },


export interface Aluno {
    id: number;
  nome: string;
  email: string;
  matricula: string;
  curso: string;
  periodo: 'MATUTINO' | 'VESPERTINO' | 'NOTURNO';
  dataCriacao: Date;
  ativo: boolean;
}


/* Importar Bootstrap */
@import 'bootstrap/dist/css/bootstrap.min.css';

/* Importar fontes e estilos do template */
@import 'assets/vendor/fontawesome-free/css/all.min.css';
@import 'https://fonts.googleapis.com/css?family=Nunito:200,200i,300,300i,400,400i,600,600i,700,700i,800,800i,900,900i';
@import 'assets/css/sb-admin-2.min.css';


npx npm install @fortawesome/fontawesome-free


"scripts": [
  "node_modules/jquery/dist/jquery.min.js",
  "node_modules/bootstrap/dist/js/bootstrap.bundle.min.js",
  "src/assets/vendor/jquery-easing/jquery.easing.min.js",
  "src/assets/js/sb-admin-2.min.js"
]
https://startbootstrap.com/theme/sb-admin-2

https://angular.dev/installation
CLS - CLEAR SCREEN


prompt


Instalar boostrap5 no projeto
npx npm install bootstrap@5 jquery @popperjs/core

# Verificar instalação
npx npm list bootstrap jquery @popperjs/core

fonte
https://fontawesome.com/start


---

## 📦 Pré-requisitos

* Node.js instalado (LTS recomendado)
* npm 7+ (ou superior)

Verificar versões:

```bash
node -v
npm -v
```

---

## 🚀 Criar projeto Angular (sem instalar CLI global)

```bash
npx @angular/cli new projeto-angular-21 --strict --style=css --routing=true
```

Opções comuns:

```bash
npx @angular/cli new nome-do-projeto \
  --routing \
  --style=scss
```

Entrar no projeto:

```bash
cd nome-do-projeto
```

---

## ▶️ Executar o projeto

```bash
npx ng serve
```

Com porta específica:

```bash
npx ng serve --port 4300
```

Abrir automaticamente no navegador:

```bash
npx ng serve --open
```

---

## 🧱 Geração de artefatos (Scaffold)

> Todos os comandos abaixo usam `npx ng generate` ou o atalho `npx ng g`

---

### 📁 Componentes

```bash
npx ng g component components/nome-componente
```

Sem arquivo de teste:

```bash
npx ng g c components/nome-componente --skip-tests
```

Com módulo específico:

```bash
npx ng g c components/nome-componente --module=app
```

---

### 🧩 Serviços

```bash
npx ng g service services/nome-servico
```

Sem teste:

```bash
npx ng g s services/nome-servico --skip-tests
```

---

### 📦 Módulos

```bash
npx ng g module modules/nome-modulo
```

Com roteamento:

```bash
npx ng g m modules/nome-modulo --routing
```

---

### 🧭 Guards

```bash
npx ng g guard guards/auth
```

Tipos comuns:

* CanActivate
* CanActivateChild
* CanDeactivate
* CanLoad

---

### 🧪 Pipes

```bash
npx ng g pipe pipes/nome-pipe
```

---

### 📜 Directives

```bash
npx ng g directive directives/nome-diretiva
```

---

### 🗂️ Models (interfaces / classes)

> O Angular CLI **não gera models automaticamente**, mas você pode criar arquivos assim:

```bash
npx ng g interface models/usuario
```

Ou classe:

```bash
npx ng g class models/usuario
```

Sem arquivo de teste:

```bash
npx ng g interface models/usuario --skip-tests
```

---

## 🧪 Testes

Executar testes unitários:

```bash
npx ng test
```

Executar testes e2e (se configurado):

```bash
npx ng e2e
```

---

## 🏗️ Build

Build para produção:

```bash
npx ng build
```

Com configuração específica:

```bash
npx ng build --configuration=production
```

---

## 🔍 Lint

```bash
npx ng lint
```

---

## 🔄 Atualizações

Ver atualizações disponíveis:

```bash
npx ng update
```

Atualizar Angular:

```bash
npx ng update @angular/core @angular/cli
```

---

## 📌 Dica para ambiente corporativo/controlado

Fixar versão do Angular CLI:

```bash
npx @angular/cli@16 new nome-do-projeto
```

Usar sempre a versão do projeto:

```bash
npx ng version
```

---

Se quiser, posso:

* 📄 gerar essa lista em **PDF ou Markdown**
* 🏗️ montar um **template padrão corporativo**
* 🧩 incluir exemplos com **standalone components**
* 🔐 adaptar para **Nx ou monorepo**

É só me dizer 👍

==============================================================================================================

# **Passo a Passo para Criar um Sistema Angular 20**

## **1. SETUP DO AMBIENTE**

### **1.1 Instalar o NodeJS**
1. Acesse: https://nodejs.org/en/
2. Baixe a versão LTS (Long Term Support)
3. Instale com configurações padrão
4. Verifique a instalação:
   ```bash
   node -v
   npm -v
   ```

### **1.2 Instalar o VSCode**
1. Acesse: https://code.visualstudio.com/
2. Baixe e instale
3. Instale a extensão "Material Icon Theme"

### **1.3 Instalar Git (opcional)**
1. Acesse: https://gitforwindows.org/
2. Baixe e instale

## **2. INSTALAR ANGULAR CLI**

```bash
# Instalar Angular CLI globalmente
npm install -g @angular/cli@20

# Verificar instalação
ng version
```

## **3. CRIAR O PROJETO**

```bash
# Criar novo projeto Angular 20
ng new projeto-agenda-tarefas --style=css --routing=true

# Durante a criação:
# - Routing: Yes
# - Stylesheet format: CSS
# - Versão: Angular 20

# Navegar para a pasta do projeto
cd projeto-agenda-tarefas
```

## **4. CONFIGURAR O PROJETO**

### **4.1 Verificar package.json**
Verifique se está usando Angular 20:
```json
{
  "dependencies": {
    "@angular/animations": "^20.0.0",
    "@angular/common": "^20.0.0",
    "@angular/compiler": "^20.0.0",
    "@angular/core": "^20.0.0",
    "@angular/forms": "^20.0.0",
    "@angular/platform-browser": "^20.0.0",
    "@angular/platform-browser-dynamic": "^20.0.0",
    "@angular/router": "^20.0.0"
  }
}
```

### **4.2 Abrir no VSCode**
```bash
code .
```

## **5. INSTALAR BOOTSTRAP E DEPENDÊNCIAS**

```bash
# Instalar Bootstrap
npm install bootstrap@5

# Instalar jQuery e dependências
npm install jquery
npm install @popperjs/core
```

## **6. CONFIGURAR ARQUIVOS ESTÁTICOS**

### **6.1 Copiar template do Bootstrap SB Admin 2**
1. Baixe o template: https://startbootstrap.com/theme/sb-admin-2
2. Extraia o conteúdo
3. Copie as pastas para:
   ```
   src/assets/vendor/
   src/assets/css/
   src/assets/js/
   ```

### **6.2 Configurar styles.css (src/styles.css)**
```css
/* Importar Bootstrap */
@import 'bootstrap/dist/css/bootstrap.min.css';

/* Importar fontes e estilos do template */
@import 'assets/vendor/fontawesome-free/css/all.min.css';
@import 'https://fonts.googleapis.com/css?family=Nunito:200,200i,300,300i,400,400i,600,600i,700,700i,800,800i,900,900i';
@import 'assets/css/sb-admin-2.min.css';
```

### **6.3 Configurar angular.json**
Adicione no array "styles":
```json
"styles": [
  "src/styles.css"
],
```

Adicione no array "scripts":
```json
"scripts": [
  "node_modules/jquery/dist/jquery.min.js",
  "node_modules/bootstrap/dist/js/bootstrap.bundle.min.js",
  "src/assets/vendor/jquery-easing/jquery.easing.min.js",
  "src/assets/js/sb-admin-2.min.js"
]
```

Cria a interface de aluno
dentro de app/interfaces/aluno.interface.ts
export interface Aluno {
    id: number;
  nome: string;
  email: string;
  matricula: string;
  curso: string;
  periodo: 'MATUTINO' | 'VESPERTINO' | 'NOTURNO';
  dataCriacao: Date;
  ativo: boolean;
}

## **7. LIMPAR COMPONENTE INICIAL**

### **7.1 Limpar app.component.html**
```html
<router-outlet></router-outlet>
```

## **8. CRIAR COMPONENTES**

```bash
# Criar componentes do sistema
ng generate component painel-principal
ng generate component cadastro-tarefas
ng generate component consulta-tarefas
```

## **9. CONFIGURAR ROTAS**

### **9.1 Configurar app-routing.module.ts**
```typescript
import { Routes } from '@angular/router';
import { PainelPrincipal } from './painel-principal/painel-principal';
import { CadastroTarefas } from './cadastro-tarefas/cadastro-tarefas';
import { ConsultaTarefas } from './consulta-tarefas/consulta-tarefas';

export const routes: Routes = [
  { path: '', redirectTo: 'painel-principal', pathMatch: 'full' },
  { path: 'painel-principal', component: PainelPrincipal },
  { path: 'cadastro-tarefas', component: CadastroTarefas },
    { path: 'consulta-tarefas', component: ConsultaTarefas  },
  ];

```
### **9.2 Atualizar app.config.ts**

import { ApplicationConfig, provideBrowserGlobalErrorListeners, provideZoneChangeDetection } from '@angular/core';
import { provideRouter } from '@angular/router';

import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideBrowserGlobalErrorListeners(),
    provideZoneChangeDetection({ eventCoalescing: true }),
    provideRouter(routes)
  ]
};

### **9.2 Atualizar app.ts**
```typescript
import { CommonModule } from '@angular/common';
import { Component, inject } from '@angular/core';
import { Router, RouterLink, RouterOutlet } from '@angular/router';

@Component({
  selector: 'app-root',
  standalone: true,
  imports: [RouterOutlet, CommonModule, RouterLink],
  templateUrl: './app.html',
  styleUrl: './app.css'
})
export class App {
  private router = inject(Router);

  // Variáveis de controle
  isCollapsed = false;
  isDropdownOpen = false;
  isLogoutModalOpen = false;
  isSidebarCollapsed = false;
  currentYear = new Date().getFullYear();

  // Método para navegação e fechar collapse
  navigateAndClose() {
    // Fecha o collapse do menu
    this.isCollapsed = false;

    // Em dispositivos móveis, fecha o sidebar também
    if (window.innerWidth < 768) {
      this.isSidebarCollapsed = false;
    }

    // A navegação acontece automaticamente pelo routerLink
  }

  // Método para alternar o collapse
  toggleCollapse(event: Event) {
    event.preventDefault();
    event.stopPropagation();
    this.isCollapsed = !this.isCollapsed;
  }

  // Método para alternar dropdown
  toggleDropdown(event: Event) {
    event.preventDefault();
    event.stopPropagation();
    this.isDropdownOpen = !this.isDropdownOpen;

    // Fecha outros elementos
    if (this.isDropdownOpen) {
      this.isCollapsed = false;
    }
  }

  // Método para alternar sidebar em dispositivos móveis
  toggleSidebar() {
    this.isSidebarCollapsed = !this.isSidebarCollapsed;
  }

  // Método para abrir modal de logout
  openLogoutModal(event: Event) {
    event.preventDefault();
    event.stopPropagation();
    this.isLogoutModalOpen = true;
    this.isDropdownOpen = false;
  }

  // Método para fechar modal de logout
  closeLogoutModal() {
    this.isLogoutModalOpen = false;
  }

  // Método para scroll to top
  scrollToTop(event: Event) {
    event.preventDefault();
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }
}


## **10. CRIAR LAYOUT PRINCIPAL**


atualizar o app.css
/* Estilos gerais */
#wrapper {
  display: flex;
}

#content-wrapper {
  flex: 1;
  overflow-x: hidden;
}

/* Estilos do Sidebar */
#accordionSidebar {
  width: 250px;
  min-height: 100vh;
  position: fixed;
  z-index: 1000;
}

/* Estilos do Content */
#content {
  flex: 1;
  margin-left: 250px; /* Igual à largura do sidebar */
}

/* Estilos para o collapse */
.collapse {
  overflow: hidden;
  transition: max-height 0.3s ease-out;
  max-height: 0;
}

.collapse.show {
  max-height: 200px;
}

/* Estilos para dropdown */
.dropdown-menu {
  display: block;
  opacity: 0;
  visibility: hidden;
  transform: translateY(-10px);
  transition: all 0.3s ease;
}

.dropdown-menu.show {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

/* Estilos para modal */
.modal {
  display: none;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  z-index: 1050;
}

.modal.show {
  display: block;
}

.modal-dialog {
  position: relative;
  top: 50%;
  transform: translateY(-50%);
  max-width: 500px;
  margin: 0 auto;
}

/* Estilos responsivos */
@media (max-width: 768px) {
  #accordionSidebar {
    margin-left: -250px;
    transition: margin-left 0.3s;
  }

  #accordionSidebar.active {
    margin-left: 0;
  }

  #content {
    margin-left: 0;
  }
}


### **10.1 Atualizar app..html**
```html
<!-- Page Wrapper -->
<div id="wrapper">

  <!-- Sidebar -->
  <ul class="navbar-nav bg-gradient-primary sidebar sidebar-dark accordion" id="accordionSidebar">

    <!-- Sidebar Brand -->
    <a class="sidebar-brand d-flex align-items-center justify-content-center" routerLink="/">
      <div class="sidebar-brand-icon">
        <i class="fas fa-calendar-alt"></i>
      </div>
      <div class="sidebar-brand-text mx-3">Agenda de Tarefas</div>
    </a>

    <!-- Divider -->
    <hr class="sidebar-divider my-0">

    <!-- Nav Item - Dashboard -->
    <li class="nav-item">
      <a class="nav-link" routerLink="painel-principal">
        <i class="fas fa-fw fa-tachometer-alt"></i>
        <span>Painel principal</span>
      </a>
    </li>

    <!-- Divider -->
    <hr class="sidebar-divider">

    <!-- Heading -->
    <div class="sidebar-heading">
      Controle de tarefas
    </div>

    <!-- Nav Item - Pages Collapse Menu -->
    <li class="nav-item">
      <a class="nav-link collapsed" href="#" (click)="toggleCollapse($event)">
        <i class="fas fa-fw fa-cog"></i>
        <span>Minhas tarefas</span>
        <i class="fas fa-fw fa-angle-down float-right mt-1"></i>
      </a>
      <div id="collapseTwo" class="collapse" [class.show]="isCollapsed">
        <div class="bg-white py-2 collapse-inner rounded">
          <h6 class="collapse-header">Selecione a ação:</h6>

          <!-- LINKS CORRIGIDOS: Usando routerLink diretamente -->
          <a class="collapse-item" routerLink="/cadastro-tarefas" (click)="navigateAndClose()">
            Cadastrar tarefas
          </a>

          <a class="collapse-item" routerLink="/consulta-tarefas" (click)="navigateAndClose()">
            Consultar tarefas
          </a>
        </div>
      </div>
    </li>

  </ul>
  <!-- End of Sidebar -->

  <!-- Content Wrapper -->
  <div id="content-wrapper" class="d-flex flex-column">

    <!-- Main Content -->
    <div id="content">

      <!-- Topbar -->
      <nav class="navbar navbar-expand navbar-light bg-white topbar mb-4 static-top shadow">

        <!-- Sidebar Toggle (Topbar) -->
        <button id="sidebarToggleTop" class="btn btn-link d-md-none rounded-circle mr-3"
                (click)="toggleSidebar()">
          <i class="fa fa-bars"></i>
        </button>

        <!-- Topbar Navbar -->
        <ul class="navbar-nav ml-auto">
          <li class="nav-item dropdown no-arrow">
            <a class="nav-link dropdown-toggle" href="#" id="userDropdown" role="button"
               (click)="toggleDropdown($event)">
              <span class="mr-2 d-none d-lg-inline text-gray-600 small">Nome do Usuário</span>
              <i class="fas fa-fw fa-angle-down"></i>
            </a>
            <div class="dropdown-menu dropdown-menu-right shadow animated--grow-in"
                 [class.show]="isDropdownOpen">
              <a class="dropdown-item" href="#">
                <i class="fas fa-user fa-sm fa-fw mr-2 text-gray-400"></i>
                Minha Conta
              </a>
              <a class="dropdown-item" href="#">
                <i class="fas fa-cogs fa-sm fa-fw mr-2 text-gray-400"></i>
                Alterar Senha
              </a>
              <div class="dropdown-divider"></div>
              <a class="dropdown-item" href="#" (click)="openLogoutModal($event)">
                <i class="fas fa-sign-out-alt fa-sm fa-fw mr-2 text-gray-400"></i>
                Sair do Sistema
              </a>
            </div>
          </li>
        </ul>

      </nav>
      <!-- End of Topbar -->

      <!-- Conteúdo Principal -->
      <div class="container-fluid">
        <router-outlet></router-outlet>
      </div>

    </div>
    <!-- End of Main Content -->

    <!-- Footer -->
    <footer class="sticky-footer bg-white">
      <div class="container my-auto">
        <div class="copyright text-center my-auto">
          <span>Copyright &copy; Sistema de Alunos {{currentYear}}</span>
        </div>
      </div>
    </footer>

  </div>
  <!-- End of Content Wrapper -->

</div>
<!-- End of Page Wrapper -->

<!-- Scroll to Top Button-->
<a class="scroll-to-top rounded" href="#page-top" (click)="scrollToTop($event)">
  <i class="fas fa-angle-up"></i>
</a>

<!-- Logout Modal-->
<div class="modal fade" id="logoutModal" tabindex="-1" role="dialog" [class.show]="isLogoutModalOpen"
     [style.display]="isLogoutModalOpen ? 'block' : 'none'">
  <div class="modal-dialog" role="document">
    <div class="modal-content">
      <div class="modal-header">
        <h5 class="modal-title">Deseja sair do sistema?</h5>
        <button class="close" type="button" (click)="closeLogoutModal()">
          <span aria-hidden="true">×</span>
        </button>
      </div>
      <div class="modal-body">Confirme para encerrar sua sessão.</div>
      <div class="modal-footer">
        <button class="btn btn-secondary" type="button" (click)="closeLogoutModal()">Cancelar</button>
        <a class="btn btn-primary" href="/">Confirmar</a>
      </div>
    </div>
  </div>
</div>


## **11. CRIAR CONTEÚDOS DOS COMPONENTES**

### **11.1 painel-principal.component.html**
```html
<div class="container-fluid">
  <div class="card shadow mb-4">
    <div class="card-header py-3">
      <h6 class="m-0 font-weight-bold text-primary">Painel Principal</h6>
    </div>
    <div class="card-body">
      <h4>Bem-vindo ao Sistema de Agenda de Tarefas!</h4>
      <p>Utilize o menu lateral para acessar as funcionalidades do sistema.</p>
    </div>
  </div>
</div>
```

### **11.2 cadastro-tarefas.component.html**
```html
<div class="container-fluid">
  <div class="card shadow mb-4">
    <div class="card-header py-3">
      <h6 class="m-0 font-weight-bold text-primary">Cadastro de Tarefas</h6>
    </div>
    <div class="card-body">
      <form>
        <div class="form-group">
          <label>Descrição da Tarefa</label>
          <input type="text" class="form-control" placeholder="Digite a descrição">
        </div>
        <div class="form-group">
          <label>Data de Entrega</label>
          <input type="date" class="form-control">
        </div>
        <button type="submit" class="btn btn-primary">Salvar Tarefa</button>
      </form>
    </div>
  </div>
</div>
```

### **11.3 consulta-tarefas.component.html**
```html
<div class="container-fluid">
  <div class="card shadow mb-4">
    <div class="card-header py-3">
      <h6 class="m-0 font-weight-bold text-primary">Consulta de Tarefas</h6>
    </div>
    <div class="card-body">
      <div class="table-responsive">
        <table class="table table-bordered">
          <thead>
            <tr>
              <th>Descrição</th>
              <th>Data</th>
              <th>Status</th>
              <th>Ações</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Reunião com equipe</td>
              <td>15/01/2024</td>
              <td><span class="badge badge-success">Concluída</span></td>
              <td>
                <button class="btn btn-sm btn-primary">Editar</button>
                <button class="btn btn-sm btn-danger">Excluir</button>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</div>
```

## **12. EXECUTAR O PROJETO**

```bash
# Iniciar o servidor de desenvolvimento
ng serve

# Acessar no navegador:
# http://localhost:4200
```

## **13. ESTRUTURA FINAL DO PROJETO**

```
projeto-agenda-tarefas/
├── src/
│   ├── app/
│   │   ├── cadastro-tarefas/
│   │   ├── consulta-tarefas/
│   │   ├── painel-principal/
│   │   ├── app-routing.module.ts
│   │   ├── app.component.html
│   │   ├── app.component.ts
│   │   └── app.module.ts
│   ├── assets/
│   │   ├── css/
│   │   ├── js/
│   │   └── vendor/
│   ├── styles.css
│   └── index.html
├── angular.json
├── package.json
└── README.md
```

## **14. PRÓXIMOS PASSOS PARA DESENVOLVIMENTO COM ALUNOS**

1. **Criar Model (Interface) para Tarefas**
2. **Implementar Service para gerenciamento de dados**
3. **Adicionar validações nos formulários**
4. **Implementar operações CRUD completas**
5. **Adicionar autenticação e autorização**
6. **Conectar com API backend**
7. **Implementar testes unitários**
8. **Deploy da aplicação**

## **DICAS PARA A AULA:**

- ✅ Use `ng serve --open` para abrir automaticamente no navegador
- ✅ Explique cada arquivo e sua função
- ✅ Mostre a estrutura SPA (Single Page Application)
- ✅ Demonstre as rotas funcionando
- ✅ Enfatize a importância do TypeScript e da tipagem
- ✅ Mostre a organização por componentes

**Pronto!** Agora você tem um projeto Angular 20 completo com layout profissional pronto para desenvolvimento com os alunos! 🚀