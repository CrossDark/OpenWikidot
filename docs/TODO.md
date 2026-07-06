针对 Go 语言的特性（强类型、高并发、接口导向、标准库强大），Wikidot 解析器的框架设计需要进行重构。Go 不适合传统的深层面向对象继承，而是推崇组合优于继承和接口抽象。同时，我们可以利用 Go 的并发特性（Goroutines 和 Channels）来优化词法分析。
以下是基于 Go 语言的 Wikidot 解析器框架设计：
1. 整体架构与数据流
Go 版本的解析器将采用清晰的管道模式，结合 Rob Pike 曾演示的基于状态机的并发词法分析器设计。
flowchart LR
    A[io.Reader<br>原始文本] --> B[Lexer<br>并发状态机]
    B -->|chan Token| C[Parser<br>递归下降解析器]
    C -->|ast.Node| D[AST<br>抽象语法树]
    D --> E[Renderer<br>访问者模式]
    E --> F[io.Writer<br>目标 HTML]
    G[ErrorCollector<br>错误收集器] --> B
    G --> C
2. 项目目录结构
遵循 Go 社区标准布局：
wikidot-parser/
├── cmd/
│   └── wikidot-parser/      # 命令行入口
│       └── main.go
├── pkg/                     # 对外暴露的核心包
│   ├── lexer/               # 词法分析
│   │   ├── lexer.go         # Lexer 核心与并发控制
│   │   ├── token.go         # Token 定义
│   │   └── states.go        # 状态机函数
│   ├── parser/              # 语法分析
│   │   ├── parser.go        # Parser 核心
│   │   ├── parser_inline.go # 内联元素解析
│   │   └── parser_block.go  # 块级元素解析
│   ├── ast/                 # 抽象语法树定义
│   │   ├── ast.go           # Node 接口与基础结构
│   │   ├── inline.go        # 斜体、粗体等节点
│   │   └── block.go         # 标题、div等节点
│   ├── renderer/            # 渲染器
│   │   ├── renderer.go      # Renderer 接口
│   │   └── html/            # HTML 渲染实现
│   │       └── html.go
│   └── errors/              # 错误处理
│       └── errors.go
├── go.mod
└── go.sum
3. 核心模块 Go 语言设计
3.1 词法分析器
利用 Go 的 Channel 实现流式、并发的词法分析。Lexer 作为生产者，Parser 作为消费者。
// pkg/lexer/token.go
package lexer
type TokenType int
const (
    TokenError TokenType = iota
    TokenEOF
    TokenText
    TokenBoldStart // **
    TokenBoldEnd   // **
    TokenItalicStart // //
    TokenHeading  // +++, 标题级别由 Lexeme 长度决定
    TokenLinkStart // [[[
    TokenLinkEnd   // ]]]
    TokenNewline
    // ... 其他 Wikidot 标记
)
type Token struct {
    Type  TokenType
    Value string
    Pos   int // 字节偏移量
    Line  int
    Col   int
}
// pkg/lexer/lexer.go
package lexer
// Lex 启动并发词法分析器，返回一个只读的 Token 通道
func Lex(input io.Reader) <-chan Token {
    tokens := make(chan Token)
    // 启动 Goroutine 进行词法分析
    go func() {
        defer close(tokens)
        // 读取 input，执行状态机逻辑
        // stateFn = lexText
        // for stateFn != nil { stateFn = stateFn(l, tokens) }
    }()
    return tokens
}
3.2 AST 节点定义
Go 中使用接口定义节点行为，使用结构体实现具体节点，并利用组合复用代码。
// pkg/ast/ast.go
package ast
// Node 是所有 AST 节点的基接口
type Node interface {
    Accept(v Visitor) // 接受访问者
    Pos() int         // 起始位置
}
// Visitor 访问者接口，用于渲染或遍历 AST
type Visitor interface {
    VisitDocument(n *Document)
    VisitText(n *Text)
    VisitBold(n *Bold)
    VisitHeading(n *Heading)
    VisitLink(n *Link)
    // ... 其他节点
}
// NodeBase 基础结构体，包含位置信息，供其他结构体组合
type NodeBase struct {
    Position int
}
func (n *NodeBase) Pos() int { return n.Position }
// 容器接口，表示可以包含子节点的节点
type Container interface {
    Node
    Children() []Node
}
// pkg/ast/inline.go
package ast
// Text 普通文本节点
type Text struct {
    NodeBase
    Value string
}
func (n *Text) Accept(v Visitor) { v.VisitText(n) }
// Bold 粗体节点
type Bold struct {
    NodeBase
    Inner []Node // 子节点
}
func (n *Bold) Accept(v Visitor) { v.VisitBold(n) }
func (n *Bold) Children() []Node { return n.Inner }
// Link 链接节点
type Link struct {
    NodeBase
    Target string
    Text   string
}
func (n *Link) Accept(v Visitor) { v.VisitLink(n) }
3.3 语法分析器
采用递归下降 策略。由于 Wikidot 语法分为块级（如 + 标题、[[div]]）和内联级（如 //italic//、[[[link]]]），Parser 也分为两层处理。
// pkg/parser/parser.go
package parser
type Parser struct {
    tokens <-chan lexer.Token // 消费 Lexer 产生的 token
    current lexer.Token
    peek    lexer.Token
    errors  *errors.Collector
}
func NewParser(tokens <-chan lexer.Token, errCollector *errors.Collector) *Parser {
    p := &Parser{
        tokens: tokens,
        errors: errCollector,
    }
    p.nextToken() // 初始化 current 和 peek
    p.nextToken()
    return p
}
// Parse 开始解析，返回 AST 根节点
func (p *Parser) Parse() *ast.Document {
    doc := &ast.Document{}
    for p.current.Type != lexer.TokenEOF {
        // 优先尝试解析块级元素
        if blockNode := p.parseBlock(); blockNode != nil {
            doc.Children = append(doc.Children, blockNode)
        } else {
            // 降级为内联元素解析（如段落）
            inlineNode := p.parseInline()
            if inlineNode != nil {
                doc.Children = append(doc.Children, inlineNode)
            }
        }
        p.nextToken()
    }
    return doc
}
// parseBlock 解析标题、代码块、Div等
func (p *Parser) parseBlock() ast.Node {
    switch p.current.Type {
    case lexer.TokenHeading:
        return p.parseHeading()
    case lexer.TokenDivStart:
        return p.parseDiv()
    // ...
    default:
        return nil // 不是块级元素
    }
}
// parseInline 解析粗体、斜体、链接等
func (p *Parser) parseInline() ast.Node {
    // 循环直到遇到块级边界或换行
    // 处理嵌套语法
}
3.4 渲染器
利用 Go 的接口和结构体嵌入，轻松实现多目标输出（HTML, Markdown 等），且类型安全。
// pkg/renderer/html/html.go
package htmlrenderer
import (
    "io"
    "wikidot-parser/pkg/ast"
)
type HTMLRenderer struct {
    w io.Writer
}
func New(w io.Writer) *HTMLRenderer {
    return &HTMLRenderer{w: w}
}
// Render 实现 ast.Visitor 接口
func (r *HTMLRenderer) VisitDocument(n *ast.Document) {
    for _, child := range n.Children {
        child.Accept(r)
    }
}
func (r *HTMLRenderer) VisitText(n *ast.Text) {
    // 注意: 实际开发中需进行 HTML 实体转义，防止 XSS
    io.WriteString(r.w, html.EscapeString(n.Value))
}
func (r *HTMLRenderer) VisitBold(n *ast.Bold) {
    io.WriteString(r.w, "<strong>")
    for _, child := range n.Children() {
        child.Accept(r)
    }
    io.WriteString(r.w, "</strong>")
}
func (r *HTMLRenderer) VisitHeading(n *ast.Heading) {
    // 根据 n.Level 输出 <h1> - <h6>
    // ...
}
3.5 错误处理
Go 推荐返回 error 或使用自定义的错误收集器，而不是抛出异常。这在解析过程中允许错误恢复，即遇到语法错误时记录下来，但继续解析后续内容。
// pkg/errors/errors.go
package errors
type ParseError struct {
    Line int
    Col  int
    Msg  string
}
func (e *ParseError) Error() string {
    return fmt.Sprintf("[Line %d, Col %d] %s", e.Line, e.Col, e.Msg)
}
type Collector struct {
    Errors []error
}
func (c *Collector) Add(err error) {
    c.Errors = append(c.Errors, err)
}
func (c *Collector) HasErrors() bool {
    return len(c.Errors) > 0
}
4. 组装与运行
最终在 main.go 中将各组件串联起来，形成完整的处理管道。
// cmd/wikidot-parser/main.go
package main
import (
    "os"
    "wikidot-parser/pkg/ast"
    "wikidot-parser/pkg/errors"
    "wikidot-parser/pkg/lexer"
    "wikidot-parser/pkg/parser"
    "wikidot-parser/pkg/renderer/html"
)
func main() {
    input := os.Stdin
    output := os.Stdout
    // 1. 初始化错误收集器
    errCollector := &errors.Collector{}
    // 2. 启动并发词法分析器
    tokenStream := lexer.Lex(input)
    // 3. 启动语法分析器
    p := parser.NewParser(tokenStream, errCollector)
    docAST := p.Parse()
    // 4. 如果有语法错误，打印错误并退出
    if errCollector.HasErrors() {
        for _, err := range errCollector.Errors {
            fmt.Fprintln(os.Stderr, err)
        }
        os.Exit(1)
    }
    // 5. 初始化 HTML 渲染器并遍历 AST
    renderer := htmlrenderer.New(output)
    docAST.Accept(renderer) // 开始渲染输出
}
5. Go 框架设计的优势
并发词法分析：Lexer 在独立的 Goroutine 中运行，通过 Channel 传递 Token，与 Parser 的处理解耦。如果解析大型 Wikidot 文件，可以实现边读取边解析边输出，内存占用极低。
强类型 AST：通过接口和结构体组合，编译器能在编译阶段检查出 AST 遍历和渲染时的类型不匹配错误。
Visitor 模式的自然实现：Go 的接口让 Visitor 模式非常自然，添加新的渲染目标（如 Markdown）只需实现 ast.Visitor 接口即可，无需修改 AST 结构。
内存效率：全程使用 io.Reader 和 io.Writer，避免将整个大文件读入内存；字符串操作可以使用 strings.Builder 进一步优化性能。
6. 后续开发建议
在实现该框架时，建议遵循以下顺序：
先完成 Token 和 ast.Node 的定义，这是数据契约。
实现最简单的 Lexer 状态机（先支持普通文本和换行，跑通管道）。
实现最简单的 Parser（只解析文本）。
实现最简单的 HTML Renderer（直接输出文本）。
然后逐步迭代，每次添加一个 Wikidot 语法特性（如先加粗体，再加标题，再加链接），形成 Red-Green-Refactor 的 TDD 循环。