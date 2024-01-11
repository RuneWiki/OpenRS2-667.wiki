## Unknown 1

### Jagex

`p.a ([Ljava/awt/Rectangle;III)V`

```
.method final a : ([Ljava/awt/Rectangle;III)V
    .code stack 7 locals 9
L0:     aload_0
L1:     getfield Field p n Ljava/awt/Canvas;
L4:     invokevirtual Method java/awt/Component getTreeLock ()Ljava/lang/Object;
L7:     astore 5
L9:     aload 5
L11:    monitorenter
L12:    iconst_0
L13:    istore 7
L15:    goto L78
L18:    aload_1
L19:    iload 7
L21:    aaload
L22:    astore 8
L24:    aload 8
L26:    getfield Field java/awt/Rectangle width I
L29:    ifle L75
L32:    aload 8
        .catch java/lang/Exception from L34 to L71 using L74
        .catch java/lang/Exception from L24 to L40 using L43
        .catch [0] from L12 to L88 using L92
        .catch java/lang/Exception from L0 to L96 using L96
L34:    getfield Field java/awt/Rectangle height I
L37:    ifle L75
L40:    goto L44
L43:    athrow
L44:    aload_0
L45:    aload 8
L47:    getfield Field java/awt/Rectangle x I
L50:    aload 8
L52:    getfield Field java/awt/Rectangle y I
L55:    aload 8
L57:    getfield Field java/awt/Rectangle width I
L60:    aload 8
L62:    getfield Field java/awt/Rectangle height I
L65:    iload_3
L66:    iload 4
L68:    invokespecial Method p K (IIIIII)V
L71:    goto L75
L74:    athrow
L75:    iinc 7 1
L78:    iload 7
L80:    iload_2
L81:    if_icmplt L18
L84:    iconst_0
L85:    putstatic Field p m Z
L88:    aload 5
L90:    monitorexit
L91:    return
L92:    aload 5
L94:    monitorexit
L95:    athrow
L96:    astore 5
L98:    aload_0
L99:    aload 5
L101:   invokespecial Method p a (Ljava/lang/Exception;)V
L104:   return
L105:   
    .end code
.end method
```

### OpenRS2

```
22:17:33.389 [main] ERROR o.o.decompiler.Slf4jFernflowerLogger - Statement cannot be decomposed although reducible!
22:17:33.389 [main] WARN  o.o.decompiler.Slf4jFernflowerLogger - Method method6448 ([Ljava/awt/Rectangle;III)V couldn't be decompiled.
java.lang.RuntimeException: parsing failure!
```

```
.method public method6448 : ([Ljava/awt/Rectangle;III)V
    .code stack 7 locals 9
L0:     aload_0
L1:     getfield Field p aCanvas9 Ljava/awt/Canvas;
L4:     invokevirtual Method java/awt/Component getTreeLock ()Ljava/lang/Object;
L7:     dup
L8:     astore 5
L10:    monitorenter
L11:    iconst_0
L12:    istore 7
L14:    goto L77
L17:    aload_1
L18:    iload 7
L20:    aaload
L21:    astore 8
L23:    aload 8
L25:    getfield Field java/awt/Rectangle width I
L28:    ifle L74
L31:    aload 8
        .catch java/lang/Exception from L33 to L70 using L73
        .catch java/lang/Exception from L23 to L39 using L42
        .catch [0] from L11 to L90 using L91
        .catch java/lang/Exception from L0 to L95 using L95
L33:    getfield Field java/awt/Rectangle height I
L36:    ifle L74
L39:    goto L43
L42:    athrow
L43:    aload_0
L44:    aload 8
L46:    getfield Field java/awt/Rectangle x I
L49:    aload 8
L51:    getfield Field java/awt/Rectangle y I
L54:    aload 8
L56:    getfield Field java/awt/Rectangle width I
L59:    aload 8
L61:    getfield Field java/awt/Rectangle height I
L64:    iload_3
L65:    iload 4
L67:    invokevirtual Method p K (IIIIII)V
L70:    goto L74
L73:    athrow
L74:    iinc 7 1
L77:    iload 7
L79:    iload_2
L80:    if_icmplt L17
L83:    iconst_0
L84:    putstatic Field Static479 aBoolean542 Z
L87:    aload 5
L89:    monitorexit
L90:    return
L91:    aload 5
L93:    monitorexit
L94:    athrow
L95:    astore 5
L97:    aload_0
L98:    aload 5
L100:   invokevirtual Method p method6447 (Ljava/lang/Exception;)V
L103:   return
```

### Old Deob

```java
try {
    synchronized (aCanvas5018.getTreeLock()) {
        for (int i_12_ = 0; i_12_ < i; i_12_++) {
            Rectangle rectangle = rectangles[i_12_];
            if (rectangle.width > 0 && rectangle.height > 0) {
                K(rectangle.x, rectangle.y, rectangle.width, rectangle.height, i_10_, i_11_);
            }
        }
        aBoolean5017 = false;
    }
} catch (Exception exception) {
    method2769(exception);
}
```

```
.method final method2770 : ([Ljava/awt/Rectangle;III)V
    .code stack 7 locals 9
L0:     aload_0
L1:     getfield Field com/jagex/p aCanvas5018 Ljava/awt/Canvas;
L4:     invokevirtual Method java/awt/Canvas getTreeLock ()Ljava/lang/Object;
L7:     dup
L8:     astore 5
L10:    monitorenter
        .catch [0] from L11 to L82 using L85
L11:    iconst_0
L12:    istore 6

        .stack append Object java/lang/Object Integer
L14:    iload 6
L16:    iload_2
L17:    if_icmpge L75
L20:    aload_1
L21:    iload 6
L23:    aaload
L24:    astore 7
L26:    aload 7
L28:    getfield Field java/awt/Rectangle width I
L31:    ifle L69
L34:    aload 7
L36:    getfield Field java/awt/Rectangle height I
L39:    ifle L69
L42:    aload_0
L43:    aload 7
L45:    getfield Field java/awt/Rectangle x I
L48:    aload 7
L50:    getfield Field java/awt/Rectangle y I
L53:    aload 7
L55:    getfield Field java/awt/Rectangle width I
L58:    aload 7
L60:    getfield Field java/awt/Rectangle height I
L63:    iload_3
L64:    iload 4
L66:    invokevirtual Method com/jagex/p K (IIIIII)V

        .stack same
L69:    iinc 6 1
L72:    goto L14

        .stack chop 1
L75:    iconst_0
L76:    putstatic Field com/jagex/p aBoolean5017 Z
L79:    aload 5
L81:    monitorexit
L82:    goto L93
        .catch [0] from L85 to L90 using L85
        .catch java/lang/Exception from L0 to L93 using L96

        .stack stack_1 Object java/lang/Throwable
L85:    astore 8
L87:    aload 5
L89:    monitorexit
L90:    aload 8
L92:    athrow

        .stack chop 1
L93:    goto L104

        .stack stack_1 Object java/lang/Exception
L96:    astore 5
L98:    aload_0
L99:    aload 5
L101:   invokevirtual Method com/jagex/p method2769 (Ljava/lang/Exception;)V

        .stack same
L104:   return
L105:   
        .linenumbertable
            L0 49
            L11 50
            L20 51
            L26 52
            L42 53
            L69 50
            L75 56
            L79 57
            L93 60
            L96 58
            L98 59
            L104 61
        .end linenumbertable
    .end code
.end method
```
