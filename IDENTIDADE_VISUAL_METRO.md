# Identidade Visual - Metrô de São Paulo

## ✅ Alterações Implementadas

### 1. Estrutura de Pastas
- ✅ Criada pasta `assets/images/logos/` para armazenar os logos
- ✅ Configurado `pubspec.yaml` para incluir os assets

### 2. Tipografia
- ✅ Configurada tipografia usando **Arial** (similar a Helvetica) como fonte principal
- ✅ Fallback para Helvetica e sans-serif
- ⚠️ **Nota**: Frutiger não está disponível no Google Fonts. Se você tiver os arquivos de fonte (.ttf), podemos adicioná-los localmente.

### 3. Nomes do Aplicativo
- ✅ Atualizado nome do app para: **"Metrô de São Paulo"**
- ✅ Adicionado nome da empresa: **"Companhia do Metropolitano de São Paulo"**
- ✅ Aplicado na tela de login/cadastro

### 4. Logos
- ✅ Tela de login/cadastro atualizada para usar o logo
- ✅ Implementado fallback caso as imagens não estejam disponíveis ainda

## 📁 Onde Colocar as Imagens

Coloque as seguintes imagens na pasta:
```
assets/images/logos/
```

### Imagens necessárias:

1. **metro_logo.png**
   - Logo com o nome "Metrô" ao lado
   - Usado na tela de login/cadastro (header principal)
   - Dimensões recomendadas: largura ~200px, altura proporcional

2. **logo_metro_quadrada.png**
   - Logo quadrada
   - Usada em ícones, favicons e elementos menores
   - Dimensões recomendadas: 96x96px ou 128x128px

## 🎨 Cores Mantidas

As cores azuis originais foram mantidas conforme solicitado:
- **Primary Color**: `#001489` (Azul escuro)
- **Primary Light**: `#3D5CFF` (Azul mais claro)
- **Primary Dark**: `#000761` (Azul ainda mais escuro)

## 📝 Próximos Passos

1. **Adicionar as imagens**:
   - Coloque `metro_logo.png` em `assets/images/logos/`
   - Coloque `logo_metro_quadrada.png` em `assets/images/logos/`

2. **Se tiver fontes Frutiger**:
   - Coloque os arquivos `.ttf` em `assets/fonts/`
   - Atualize o `pubspec.yaml` com a configuração das fontes
   - Atualize `app_theme.dart` para usar Frutiger

3. **Aplicar logos em outras telas** (opcional):
   - AppBar principal
   - Splash screen
   - Favicon (web)

## 🔧 Arquivos Modificados

- `pubspec.yaml` - Adicionado assets
- `lib/utils/app_constants.dart` - Atualizado nomes
- `lib/utils/app_theme.dart` - Atualizada tipografia
- `lib/screens/auth_screen.dart` - Adicionado logo
- `assets/images/logos/README.md` - Instruções criadas

