# Example of data spit out after parsing by ast-library


	     0  *ast.File {
	     1  .  Package: service.go:1:1
	     2  .  Name: *ast.Ident {
	     3  .  .  NamePos: service.go:1:9
	     4  .  .  Name: "anotherRestExample"
	     5  .  }
	     6  .  Decls: []ast.Decl (len = 3) {
	     7  .  .  0: *ast.GenDecl {
	     8  .  .  .  Doc: *ast.CommentGroup {
	     9  .  .  .  .  List: []*ast.Comment (len = 1) {
	    10  .  .  .  .  .  0: *ast.Comment {
	    11  .  .  .  .  .  .  Slash: service.go:5:1
	    12  .  .  .  .  .  .  Text: "// @RestService( path = \"/api/tour\" )"
	    13  .  .  .  .  .  }
	    14  .  .  .  .  }
	    15  .  .  .  }
	    16  .  .  .  TokPos: service.go:6:1
	    17  .  .  .  Tok: type
	    18  .  .  .  Lparen: -
	    19  .  .  .  Specs: []ast.Spec (len = 1) {
	    20  .  .  .  .  0: *ast.TypeSpec {
	    21  .  .  .  .  .  Name: *ast.Ident {
	    22  .  .  .  .  .  .  NamePos: service.go:6:6
	    23  .  .  .  .  .  .  Name: "TourService"
	    24  .  .  .  .  .  .  Obj: *ast.Object {
	    25  .  .  .  .  .  .  .  Kind: type
	    26  .  .  .  .  .  .  .  Name: "TourService"
	    27  .  .  .  .  .  .  .  Decl: *(obj @ 20)
	    28  .  .  .  .  .  .  }
	    29  .  .  .  .  .  }
	    30  .  .  .  .  .  Type: *ast.StructType {
	    31  .  .  .  .  .  .  Struct: service.go:6:18
	    32  .  .  .  .  .  .  Fields: *ast.FieldList {
	    33  .  .  .  .  .  .  .  Opening: service.go:6:24
	    34  .  .  .  .  .  .  .  Closing: service.go:6:25
	    35  .  .  .  .  .  .  }
	    36  .  .  .  .  .  .  Incomplete: false
	    37  .  .  .  .  .  }
	    38  .  .  .  .  }
	    39  .  .  .  }
	    40  .  .  .  Rparen: -
	    41  .  .  }
	    42  .  .  1: *ast.GenDecl {
	    43  .  .  .  TokPos: service.go:8:1
	    44  .  .  .  Tok: type
	    45  .  .  .  Lparen: -
	    46  .  .  .  Specs: []ast.Spec (len = 1) {
	    47  .  .  .  .  0: *ast.TypeSpec {
	    48  .  .  .  .  .  Name: *ast.Ident {
	    49  .  .  .  .  .  .  NamePos: service.go:8:6
	    50  .  .  .  .  .  .  Name: "EtappeResult"
	    51  .  .  .  .  .  .  Obj: *ast.Object {
	    52  .  .  .  .  .  .  .  Kind: type
	    53  .  .  .  .  .  .  .  Name: "EtappeResult"
	    54  .  .  .  .  .  .  .  Decl: *(obj @ 47)
	    55  .  .  .  .  .  .  }
	    56  .  .  .  .  .  }
	    57  .  .  .  .  .  Type: *ast.StructType {
	    58  .  .  .  .  .  .  Struct: service.go:8:19
	    59  .  .  .  .  .  .  Fields: *ast.FieldList {
	    60  .  .  .  .  .  .  .  Opening: service.go:8:25
	    61  .  .  .  .  .  .  .  Closing: service.go:8:26
	    62  .  .  .  .  .  .  }
	    63  .  .  .  .  .  .  Incomplete: false
	    64  .  .  .  .  .  }
	    65  .  .  .  .  }
	    66  .  .  .  }
	    67  .  .  .  Rparen: -
	    68  .  .  }
	    69  .  .  2: *ast.FuncDecl {
	    70  .  .  .  Doc: *ast.CommentGroup {
	    71  .  .  .  .  List: []*ast.Comment (len = 1) {
	    72  .  .  .  .  .  0: *ast.Comment {
	    73  .  .  .  .  .  .  Slash: service.go:10:1
	    74  .  .  .  .  .  .  Text: "// @RestOperation( method = \"PUT\", path = \"/{year}/etappe/{etappeUid}\" )"
	    75  .  .  .  .  .  }
	    76  .  .  .  .  }
	    77  .  .  .  }
	    78  .  .  .  Recv: *ast.FieldList {
	    79  .  .  .  .  Opening: service.go:11:6
	    80  .  .  .  .  List: []*ast.Field (len = 1) {
	    81  .  .  .  .  .  0: *ast.Field {
	    82  .  .  .  .  .  .  Names: []*ast.Ident (len = 1) {
	    83  .  .  .  .  .  .  .  0: *ast.Ident {
	    84  .  .  .  .  .  .  .  .  NamePos: service.go:11:7
	    85  .  .  .  .  .  .  .  .  Name: "ts"
	    86  .  .  .  .  .  .  .  .  Obj: *ast.Object {
	    87  .  .  .  .  .  .  .  .  .  Kind: var
	    88  .  .  .  .  .  .  .  .  .  Name: "ts"
	    89  .  .  .  .  .  .  .  .  .  Decl: *(obj @ 81)
	    90  .  .  .  .  .  .  .  .  }
	    91  .  .  .  .  .  .  .  }
	    92  .  .  .  .  .  .  }
	    93  .  .  .  .  .  .  Type: *ast.StarExpr {
	    94  .  .  .  .  .  .  .  Star: service.go:11:10
	    95  .  .  .  .  .  .  .  X: *ast.Ident {
	    96  .  .  .  .  .  .  .  .  NamePos: service.go:11:11
	    97  .  .  .  .  .  .  .  .  Name: "TourService"
	    98  .  .  .  .  .  .  .  .  Obj: *(obj @ 24)
	    99  .  .  .  .  .  .  .  }
	   100  .  .  .  .  .  .  }
	   101  .  .  .  .  .  }
	   102  .  .  .  .  }
	   103  .  .  .  .  Closing: service.go:11:22
	   104  .  .  .  }
	   105  .  .  .  Name: *ast.Ident {
	   106  .  .  .  .  NamePos: service.go:11:24
	   107  .  .  .  .  Name: "addEtappeResults"
	   108  .  .  .  }
	   109  .  .  .  Type: *ast.FuncType {
	   110  .  .  .  .  Func: service.go:11:1
	   111  .  .  .  .  Params: *ast.FieldList {
	   112  .  .  .  .  .  Opening: service.go:11:40
	   113  .  .  .  .  .  List: []*ast.Field (len = 3) {
	   114  .  .  .  .  .  .  0: *ast.Field {
	   115  .  .  .  .  .  .  .  Names: []*ast.Ident (len = 1) {
	   116  .  .  .  .  .  .  .  .  0: *ast.Ident {
	   117  .  .  .  .  .  .  .  .  .  NamePos: service.go:11:41
	   118  .  .  .  .  .  .  .  .  .  Name: "year"
	   119  .  .  .  .  .  .  .  .  .  Obj: *ast.Object {
	   120  .  .  .  .  .  .  .  .  .  .  Kind: var
	   121  .  .  .  .  .  .  .  .  .  .  Name: "year"
	   122  .  .  .  .  .  .  .  .  .  .  Decl: *(obj @ 114)
	   123  .  .  .  .  .  .  .  .  .  }
	   124  .  .  .  .  .  .  .  .  }
	   125  .  .  .  .  .  .  .  }
	   126  .  .  .  .  .  .  .  Type: *ast.Ident {
	   127  .  .  .  .  .  .  .  .  NamePos: service.go:11:46
	   128  .  .  .  .  .  .  .  .  Name: "int"
	   129  .  .  .  .  .  .  .  }
	   130  .  .  .  .  .  .  }
	   131  .  .  .  .  .  .  1: *ast.Field {
	   132  .  .  .  .  .  .  .  Names: []*ast.Ident (len = 1) {
	   133  .  .  .  .  .  .  .  .  0: *ast.Ident {
	   134  .  .  .  .  .  .  .  .  .  NamePos: service.go:11:51
	   135  .  .  .  .  .  .  .  .  .  Name: "etappeUid"
	   136  .  .  .  .  .  .  .  .  .  Obj: *ast.Object {
	   137  .  .  .  .  .  .  .  .  .  .  Kind: var
	   138  .  .  .  .  .  .  .  .  .  .  Name: "etappeUid"
	   139  .  .  .  .  .  .  .  .  .  .  Decl: *(obj @ 131)
	   140  .  .  .  .  .  .  .  .  .  }
	   141  .  .  .  .  .  .  .  .  }
	   142  .  .  .  .  .  .  .  }
	   143  .  .  .  .  .  .  .  Type: *ast.Ident {
	   144  .  .  .  .  .  .  .  .  NamePos: service.go:11:61
	   145  .  .  .  .  .  .  .  .  Name: "string"
	   146  .  .  .  .  .  .  .  }
	   147  .  .  .  .  .  .  }
	   148  .  .  .  .  .  .  2: *ast.Field {
	   149  .  .  .  .  .  .  .  Names: []*ast.Ident (len = 1) {
	   150  .  .  .  .  .  .  .  .  0: *ast.Ident {
	   151  .  .  .  .  .  .  .  .  .  NamePos: service.go:11:69
	   152  .  .  .  .  .  .  .  .  .  Name: "results"
	   153  .  .  .  .  .  .  .  .  .  Obj: *ast.Object {
	   154  .  .  .  .  .  .  .  .  .  .  Kind: var
	   155  .  .  .  .  .  .  .  .  .  .  Name: "results"
	   156  .  .  .  .  .  .  .  .  .  .  Decl: *(obj @ 148)
	   157  .  .  .  .  .  .  .  .  .  }
	   158  .  .  .  .  .  .  .  .  }
	   159  .  .  .  .  .  .  .  }
	   160  .  .  .  .  .  .  .  Type: *ast.Ident {
	   161  .  .  .  .  .  .  .  .  NamePos: service.go:11:77
	   162  .  .  .  .  .  .  .  .  Name: "EtappeResult"
	   163  .  .  .  .  .  .  .  .  Obj: *(obj @ 51)
	   164  .  .  .  .  .  .  .  }
	   165  .  .  .  .  .  .  }
	   166  .  .  .  .  .  }
	   167  .  .  .  .  .  Closing: service.go:11:89
	   168  .  .  .  .  }
	   169  .  .  .  .  Results: *ast.FieldList {
	   170  .  .  .  .  .  Opening: -
	   171  .  .  .  .  .  List: []*ast.Field (len = 1) {
	   172  .  .  .  .  .  .  0: *ast.Field {
	   173  .  .  .  .  .  .  .  Type: *ast.Ident {
	   174  .  .  .  .  .  .  .  .  NamePos: service.go:11:91
	   175  .  .  .  .  .  .  .  .  Name: "error"
	   176  .  .  .  .  .  .  .  }
	   177  .  .  .  .  .  .  }
	   178  .  .  .  .  .  }
	   179  .  .  .  .  .  Closing: -
	   180  .  .  .  .  }
	   181  .  .  .  }
	   182  .  .  .  Body: *ast.BlockStmt {
	   183  .  .  .  .  Lbrace: service.go:11:97
	   184  .  .  .  .  List: []ast.Stmt (len = 1) {
	   185  .  .  .  .  .  0: *ast.ReturnStmt {
	   186  .  .  .  .  .  .  Return: service.go:12:2
	   187  .  .  .  .  .  .  Results: []ast.Expr (len = 1) {
	   188  .  .  .  .  .  .  .  0: *ast.Ident {
	   189  .  .  .  .  .  .  .  .  NamePos: service.go:12:9
	   190  .  .  .  .  .  .  .  .  Name: "nil"
	   191  .  .  .  .  .  .  .  }
	   192  .  .  .  .  .  .  }
	   193  .  .  .  .  .  }
	   194  .  .  .  .  }
	   195  .  .  .  .  Rbrace: service.go:13:1
	   196  .  .  .  }
	   197  .  .  }
	   198  .  }
	   199  .  Scope: *ast.Scope {
	   200  .  .  Objects: map[string]*ast.Object (len = 2) {
	   201  .  .  .  "TourService": *(obj @ 24)
	   202  .  .  .  "EtappeResult": *(obj @ 51)
	   203  .  .  }
	   204  .  }
	   205  .  Unresolved: []*ast.Ident (len = 4) {
	   206  .  .  0: *(obj @ 126)
	   207  .  .  1: *(obj @ 143)
	   208  .  .  2: *(obj @ 173)
	   209  .  .  3: *(obj @ 188)
	   210  .  }
	   211  .  Comments: []*ast.CommentGroup (len = 3) {
	   212  .  .  0: *ast.CommentGroup {
	   213  .  .  .  List: []*ast.Comment (len = 1) {
	   214  .  .  .  .  0: *ast.Comment {
	   215  .  .  .  .  .  Slash: service.go:3:1
	   216  .  .  .  .  .  Text: "//go:generate golangAnnotations -input-dir ."
	   217  .  .  .  .  }
	   218  .  .  .  }
	   219  .  .  }
	   220  .  .  1: *(obj @ 8)
	   221  .  .  2: *(obj @ 70)
	   222  .  }
	   223  }