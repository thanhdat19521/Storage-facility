# Tài liệu xây dưng tool build library (ReactTs + Vite)

## Step

### 1. Install project

```bash
npm create vite@latest
```

### 2. Create vscode configuration file

```
.vscode/settings.json
```

- Thêm cấu hình trong file `settings.json`

```
{
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode"
}
```

### 3. Install prettier - format code

```bash
npm i prettier -D
```

- Tạo file `.prettierrc.json`
- Thêm cấu hình

```
{
  "trailingComma": "es5",
  "tabWidth": 2,
  "semi": false,
  "singleQuote": true
}
```

### 4. Install husky (pre-commit)

- Install

```bash
npm install --save-dev husky
```
- Init hook
```bash
npx husky init
```
Setup những script cần chạy vào `.husky/pre-commit`

### 5. Install @types/node và vite-plugin-dts
```bash
npm i @types/node vite-plugin-dts -D
```

### 6. Update configuration `vite.config.ts`
```
export default defineConfig({
    build: {
        lib: {
            entry: path.resolve(__dirname, "src/index.ts"),
            name: [name library],
            fileName: (format) => `index.${format}.js`,
        },
        rollupOptions: {
            external: ["react", "react-dom"],
            output: {
                globals: {
                    react: "React",
                    "react-dom": "ReactDOM"
                }
            }
        },
        cssCodeSplit: true,
        sourcemap: true,
        emptyOutDir: true
    },
    plugins: [
        react(),
        dts({
            insertTypesEntry: true,
            rollupTypes: true,
            outDir: "./dist/types",
            tsconfigPath: "tsconfig.app.json"
        })
    ],
})
```
`cssCodeSplit`: bật/tắt tách riêng css khỏi js

`sourcemap`: bật/tắt tạo file .map - debug ứng dựng/libraries

`emptyOutDir`: bật/tắt xóa toàn bộ bội dung build trước đó nêu có - đảm bảo thư mục build sạch sẽ

`insertTypesEntry:` bật/tắt tự động thêm `types` vào `package.json`

`rollupTypes`: bật/tắt gộm file `.d.ts` sau khi tạo ra nhiều file

`outDir`: Nơi xuất file `.d.ts` sau khi build

### 7. Update config `package.json`
```
"exports": {
    ".": {
        "types": "./dist/types/index.d.ts",
        "import": "./dist/index.es.js",
        "require": "./dist/index.umd.js"
    },
    "./dist/index.css": "./dist/index.css",
    "./style.css": "./dist/index.css"
},
"style": "./dist/index.css",
"files": [
    "dist"
],
"publishConfig": {
    "access": "public"
}
```
`types`: Đường dẫn đến file `.d.ts` cho Typescript autocomplete & kiểm tra

`import`: file ES module (ESM) dùng cho `import` (modern bundlers như Vite, Webpack, Rollup)

`require`: file UMD/CommonJS dùng cho `require()` (Node.js cũ, hoặc dùng UMD trên trình duyệt)

`./dist/index.css` và `./style.css` cho phép người dùng import CSS theo 2 cách:
```
import "your-lib/dist/index.css"
// hoặc
import "your-lib/style.css"
```
`style`: Định nghĩa file css chính của thư viện

`files`: Chỉ public các file/thư mục nào lên npm

`publishConfig`: Cấu hình cách thư viện được public lên npm

### 8. Update config typescript
> Thêm cấu hình `compilerOptions` vào tất cả những file config của typescript

`noEmit: false`	Cho phép emit output (.d.ts)

`composite: true`	Cho phép tsc dùng build mode (tsc -b)

`declaration: true`	Tạo file .d.ts (declaration types) cho thư viện

`emitDeclarationOnly: true`	Chỉ xuất .d.ts, không xuất .js

> Thêm cấu hình `compilerOptions` vào file chính của typescript `tsconfig.json`

`declarationDir: "dist/types"`	Xuất file .d.ts vào thư mục này

`rootDir: "src"`	Chỉ định thư mục gốc chứa source

`outDir: "dist/types"`	Nơi xuất file build (trùng với declarationDir)

`jsx: "react-jsx"`

> Thêm cấu hình `include` vào file chính của typescript `tsconfig.json`

```
"include": [
    "src",
    "./index.ts"
],
```

### 9. Tạo file `src/index.ts`
Import các file css của dự án/library

Export các `function`, `component`... của dự án/library
