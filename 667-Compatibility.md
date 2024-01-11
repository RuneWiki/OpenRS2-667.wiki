# Overview

Obfuscated client has 896 classes and 10158 methods.

210 methods failed to decompile - that makes it **97.9% decompiled!**

Bytecode dumps for offline analysis:  
https://media.itspazaz.com/2024/01/2011-jagex.zip  
https://media.itspazaz.com/2024/01/2011-deob.zip  
https://media.itspazaz.com/2024/01/openrs2-deob.zip

# Applet_Sub1

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method run ()V couldn't be decompiled.
```
</details>

<details>
    <summary>Obfuscated Bytecode</summary>

```
.method public final run : ()V
    .code stack 8 locals 7
L0:     getstatic Field client sb I
L3:     istore 6
L5:     getstatic Field kh M I
L8:     iconst_1
L9:     iadd
L10:    putstatic Field kh M I
L13:    getstatic Field vq D Ljava/lang/String;
L16:    ifnull L221
L19:    getstatic Field vq D Ljava/lang/String;
L22:    invokevirtual Method java/lang/String toLowerCase ()Ljava/lang/String;
L25:    astore_3
L26:    aload_3
L27:    getstatic Field kh lb [Ljava/lang/String;
L30:    bipush 19
L32:    aaload
L33:    invokevirtual Method java/lang/String indexOf (Ljava/lang/String;)I
L36:    iconst_m1
L37:    ixor
L38:    ifne L59
L41:    aload_3
L42:    getstatic Field kh lb [Ljava/lang/String;
L45:    bipush 26
L47:    aaload
L48:    invokevirtual Method java/lang/String indexOf (Ljava/lang/String;)I
L51:    iconst_m1
L52:    if_icmpeq L153
L55:    goto L59
L58:    athrow
L59:    getstatic Field vq q Ljava/lang/String;
L62:    astore 4
L64:    aload 4
L66:    getstatic Field kh lb [Ljava/lang/String;
L69:    bipush 21
L71:    aaload
L72:    invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L75:    ifne L132
L78:    aload 4
L80:    getstatic Field kh lb [Ljava/lang/String;
L83:    bipush 22
L85:    aaload
L86:    invokevirtual Method java/lang/String startsWith (Ljava/lang/String;)Z
L89:    ifne L132
L92:    goto L96
L95:    athrow
L96:    aload 4
L98:    getstatic Field kh lb [Ljava/lang/String;
L101:   bipush 16
L103:   aaload
L104:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L107:   ifne L132
L110:   goto L114
L113:   athrow
L114:   aload 4
L116:   getstatic Field kh lb [Ljava/lang/String;
L119:   bipush 20
L121:   aaload
L122:   invokevirtual Method java/lang/String startsWith (Ljava/lang/String;)Z
L125:   ifeq L221
L128:   goto L132
L131:   athrow
L132:   aload_0
L133:   getstatic Field kh lb [Ljava/lang/String;
L136:   bipush 27
L138:   aaload
L139:   bipush 39
L141:   invokevirtual Method kh a (Ljava/lang/String;B)V
L144:   iload 6
L146:   ifeq L575
L149:   goto L153
L152:   athrow
L153:   aload_3
L154:   getstatic Field kh lb [Ljava/lang/String;
L157:   bipush 23
L159:   aaload
L160:   invokevirtual Method java/lang/String indexOf (Ljava/lang/String;)I
L163:   iconst_m1
L164:   if_icmpeq L221
L167:   goto L171
L170:   athrow
L171:   getstatic Field vq q Ljava/lang/String;
L174:   ifnull L200
L177:   goto L181
L180:   athrow
L181:   getstatic Field vq q Ljava/lang/String;
L184:   getstatic Field kh lb [Ljava/lang/String;
L187:   bipush 25
L189:   aaload
L190:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L193:   ifeq L221
L196:   goto L200
L199:   athrow
L200:   aload_0
L201:   getstatic Field kh lb [Ljava/lang/String;
L204:   bipush 27
L206:   aaload
L207:   bipush 39
L209:   invokevirtual Method kh a (Ljava/lang/String;B)V
L212:   iload 6
L214:   ifeq L575
L217:   goto L221
L220:   athrow
L221:   getstatic Field vq q Ljava/lang/String;
L224:   ifnull L354
L227:   goto L231
L230:   athrow
L231:   getstatic Field vq q Ljava/lang/String;
L234:   getstatic Field kh lb [Ljava/lang/String;
L237:   bipush 24
L239:   aaload
L240:   invokevirtual Method java/lang/String startsWith (Ljava/lang/String;)Z
L243:   ifeq L354
L246:   goto L250
L249:   athrow
L250:   iconst_2
L251:   istore_3
L252:   iconst_0
L253:   istore 4
L255:   iload 6
L257:   ifeq L314
L260:   getstatic Field vq q Ljava/lang/String;
L263:   iload_3
L264:   invokevirtual Method java/lang/String charAt (I)C
L267:   goto L271
L270:   athrow
L271:   istore 5
L273:   iload 5
L275:   iconst_m1
L276:   ixor
L277:   bipush -49
L279:   if_icmpgt L328
L282:   iload 5
L284:   bipush 57
L286:   if_icmple L298
L289:   iload 6
L291:   ifeq L328
L294:   goto L298
L297:   athrow
L298:   iinc 3 1
L301:   iload 5
L303:   bipush 48
L305:   iload 4
L307:   bipush 10
L309:   imul
L310:   isub
L311:   isub
L312:   istore 4
L314:   iload_3
L315:   iconst_m1
L316:   ixor
L317:   getstatic Field vq q Ljava/lang/String;
L320:   invokevirtual Method java/lang/String length ()I
L323:   iconst_m1
L324:   ixor
L325:   if_icmpgt L260
L328:   iload 4
L330:   iconst_m1
L331:   ixor
L332:   iload 6
L334:   ifne L271
L337:   goto L341
L340:   athrow
L341:   bipush -6
        .catch java/lang/Throwable from L343 to L350 using L353
        .catch java/lang/Throwable from L284 to L294 using L297
        .catch java/lang/Throwable from L255 to L267 using L270
        .catch java/lang/Throwable from L221 to L246 using L249
        .catch java/lang/Throwable from L200 to L227 using L230
        .catch java/lang/Throwable from L184 to L217 using L220
        .catch java/lang/Throwable from L171 to L196 using L199
        .catch java/lang/Throwable from L153 to L177 using L180
        .catch java/lang/Throwable from L132 to L167 using L170
        .catch java/lang/Throwable from L116 to L149 using L152
        .catch java/lang/Throwable from L98 to L128 using L131
        .catch java/lang/Throwable from L80 to L110 using L113
        .catch java/lang/Throwable from L64 to L92 using L95
        .catch java/lang/Throwable from L26 to L55 using L58
        .catch java/lang/Throwable from L314 to L337 using L340
L343:   if_icmpgt L354
L346:   iconst_1
L347:   putstatic Field oka a Z
L350:   goto L354
L353:   athrow
L354:   getstatic Field ema j Lkh;
L357:   astore_3
L358:   getstatic Field fca a Ljava/applet/Applet;
L361:   ifnull L368
L364:   getstatic Field fca a Ljava/applet/Applet;
L367:   astore_3
L368:   getstatic Field vq v Ljava/lang/reflect/Method;
L371:   astore 4
L373:   aload 4
L375:   ifnull L402
        .catch java/lang/Throwable from L378 to L395 using L398
L378:   aload 4
L380:   aload_3
L381:   iconst_1
L382:   anewarray java/lang/Object
L385:   dup
L386:   iconst_0
L387:   getstatic Field java/lang/Boolean TRUE Ljava/lang/Boolean;
L390:   aastore
L391:   invokevirtual Method java/lang/reflect/Method invoke (Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
L394:   pop
L395:   goto L402
L398:   pop
L399:   goto L402
L402:   bipush -121
L404:   invokestatic Method nda e (B)V
L407:   iconst_1
L408:   invokestatic Method el a (Z)V
L411:   aload_0
L412:   bipush -50
L414:   invokevirtual Method kh i (I)V
L417:   aload_0
L418:   bipush 85
L420:   invokevirtual Method kh h (I)V
L423:   iconst_4
L424:   invokestatic Method rv c (I)Lnl;
L427:   putstatic Field sv hb Lnl;
L430:   iload 6
L432:   ifeq L513
L435:   getstatic Field sv hb Lnl;
L438:   getstatic Field ke e J
L441:   bipush 75
L443:   invokevirtual Method nl a (JI)I
L446:   putstatic Field bba Z I
L449:   iconst_0
L450:   goto L454
L453:   athrow
L454:   istore 5
        .catch java/lang/Throwable from L456 to L468 using L471
        .catch java/lang/Throwable from L402 to L450 using L453
L456:   iload 6
L458:   ifeq L475
L461:   aload_0
L462:   sipush -15337
L465:   invokespecial Method kh f (I)V
L468:   goto L472
L471:   athrow
L472:   iinc 5 1
        .catch java/lang/Throwable from L475 to L498 using L501
L475:   iload 5
L477:   iconst_m1
L478:   ixor
L479:   getstatic Field bba Z I
L482:   iconst_m1
L483:   ixor
L484:   if_icmpgt L461
L487:   aload_0
L488:   bipush -74
L490:   invokespecial Method kh e (I)V
L493:   iload 6
L495:   ifne L472
L498:   goto L502
L501:   athrow
L502:   getstatic Field oaa b Lvq;
L505:   getstatic Field nla T Ljava/awt/Canvas;
L508:   bipush 102
L510:   invokestatic Method c a (Lvq;Ljava/lang/Object;B)V
        .catch java/lang/Throwable from L513 to L534 using L537
        .catch java/lang/ThreadDeath from L13 to L541 using L544
        .catch java/lang/Throwable from L13 to L541 using L547
        .catch [0] from L13 to L575 using L579
        .catch java/lang/RuntimeException from L5 to L596 using L596
L513:   getstatic Field tb c J
L516:   lconst_0
L517:   lcmp
L518:   ifeq L435
L521:   iconst_0
L522:   invokestatic Method sj a (Z)J
L525:   getstatic Field tb c J
L528:   lcmp
L529:   iload 6
L531:   ifne L454
L534:   goto L538
L537:   athrow
L538:   iflt L435
L541:   goto L575
L544:   astore_3
L545:   aload_3
L546:   athrow
L547:   astore_3
L548:   aload_3
L549:   aload_0
L550:   bipush 10
L552:   invokevirtual Method kh a (I)Ljava/lang/String;
L555:   bipush -117
L557:   invokestatic Method hi a (Ljava/lang/Throwable;Ljava/lang/String;I)V
L560:   aload_0
L561:   getstatic Field kh lb [Ljava/lang/String;
L564:   bipush 18
L566:   aaload
L567:   bipush 39
L569:   invokevirtual Method kh a (Ljava/lang/String;B)V
L572:   goto L575
L575:   jsr L585
L578:   return
L579:   astore_1
L580:   jsr L585
L583:   aload_1
L584:   athrow
L585:   astore_2
L586:   aload_0
L587:   sipush 16529
L590:   iconst_1
L591:   invokespecial Method kh a (IZ)V
L594:   ret 2
L596:   astore_1
L597:   aload_1
L598:   new java/lang/StringBuffer
L601:   dup
L602:   getstatic Field kh lb [Ljava/lang/String;
L605:   bipush 17
L607:   aaload
L608:   invokespecial Method java/lang/StringBuffer <init> (Ljava/lang/String;)V
L611:   bipush 41
L613:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L616:   invokevirtual Method java/lang/StringBuffer toString ()Ljava/lang/String;
L619:   invokestatic Method hd a (Ljava/lang/Throwable;Ljava/lang/String;)Lfl;
L622:   athrow
L623:   
    .end code
.end method
```
</details>

<details>
    <summary>2011 Deob Bytecode</summary>

```
.method public final run : ()V
    .code stack 6 locals 5
L0:     getstatic Field GameStub anInt33 I
L3:     iconst_1
L4:     iadd
L5:     putstatic Field GameStub anInt33 I
L8:     getstatic Field SignLink aString3989 Ljava/lang/String;
L11:    ifnull L150
L14:    getstatic Field SignLink aString3989 Ljava/lang/String;
L17:    invokevirtual Method java/lang/String toLowerCase ()Ljava/lang/String;
L20:    astore_1
L21:    aload_1
L22:    ldc "sun"
L24:    invokevirtual Method java/lang/String indexOf (Ljava/lang/String;)I
L27:    iconst_m1
L28:    ixor
L29:    ifne L42
L32:    aload_1
L33:    ldc "apple"
L35:    invokevirtual Method java/lang/String indexOf (Ljava/lang/String;)I
L38:    iconst_m1
L39:    if_icmpeq L104
L42:    getstatic Field SignLink aString3995 Ljava/lang/String;
L45:    astore_2
L46:    aload_2
L47:    ldc "1.1"
L49:    invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L52:    ifne L82
L55:    aload_2
L56:    ldc "1.1."
L58:    invokevirtual Method java/lang/String startsWith (Ljava/lang/String;)Z
L61:    ifne L82
L64:    aload_2
L65:    ldc "1.2"
L67:    invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L70:    ifne L82
L73:    aload_2
L74:    ldc "1.2."
L76:    invokevirtual Method java/lang/String startsWith (Ljava/lang/String;)Z
L79:    ifeq L101
L82:    aload_0
L83:    ldc "wrongjava"
L85:    bipush 39
L87:    invokevirtual Method GameStub method90 (Ljava/lang/String;B)V
L90:    aload_0
L91:    sipush 16529
L94:    iconst_1
L95:    invokespecial Method GameStub method84 (IZ)V
L98:    goto L443
L101:   goto L150
L104:   aload_1
L105:   ldc "ibm"
L107:   invokevirtual Method java/lang/String indexOf (Ljava/lang/String;)I
L110:   iconst_m1
L111:   if_icmpeq L150
L114:   getstatic Field SignLink aString3995 Ljava/lang/String;
L117:   ifnull L131
L120:   getstatic Field SignLink aString3995 Ljava/lang/String;
L123:   ldc "1.4.2"
L125:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L128:   ifeq L150
L131:   aload_0
L132:   ldc "wrongjava"
L134:   bipush 39
L136:   invokevirtual Method GameStub method90 (Ljava/lang/String;B)V
L139:   aload_0
L140:   sipush 16529
L143:   iconst_1
L144:   invokespecial Method GameStub method84 (IZ)V
L147:   goto L443
L150:   getstatic Field SignLink aString3995 Ljava/lang/String;
L153:   ifnull L238
L156:   getstatic Field SignLink aString3995 Ljava/lang/String;
L159:   ldc "1."
L161:   invokevirtual Method java/lang/String startsWith (Ljava/lang/String;)Z
L164:   ifeq L238
L167:   iconst_2
L168:   istore_1
L169:   iconst_0
L170:   istore_2
L171:   iload_1
L172:   iconst_m1
L173:   ixor
L174:   getstatic Field SignLink aString3995 Ljava/lang/String;
L177:   invokevirtual Method java/lang/String length ()I
L180:   iconst_m1
L181:   ixor
L182:   if_icmple L226
L185:   getstatic Field SignLink aString3995 Ljava/lang/String;
L188:   iload_1
L189:   invokevirtual Method java/lang/String charAt (I)C
L192:   istore_3
L193:   iload_3
L194:   iconst_m1
L195:   ixor
L196:   bipush -49
L198:   if_icmpgt L226
L201:   iload_3
L202:   bipush 57
L204:   if_icmple L210
L207:   goto L226
L210:   iinc 1 1
L213:   iload_3
L214:   bipush 48
L216:   iload_2
L217:   bipush 10
L219:   imul
L220:   isub
L221:   isub
L222:   istore_2
L223:   goto L171
L226:   iload_2
L227:   iconst_m1
L228:   ixor
L229:   bipush -6
L231:   if_icmpgt L238
L234:   iconst_1
L235:   putstatic Field Class250 aBoolean3175 Z
L238:   getstatic Field Class82 aGameStub1123 LGameStub;
L241:   astore_1
L242:   getstatic Field Class96 anApplet1270 Ljava/applet/Applet;
L245:   ifnull L252
L248:   getstatic Field Class96 anApplet1270 Ljava/applet/Applet;
L251:   astore_1
L252:   getstatic Field SignLink aMethod4000 Ljava/lang/reflect/Method;
L255:   astore_2
L256:   aload_2
L257:   ifnull L280
        .catch java/lang/Throwable from L260 to L276 using L279
        .catch java/lang/Throwable from L8 to L90 using L398
        .catch java/lang/Throwable from L101 to L139 using L398
        .catch java/lang/Throwable from L150 to L387 using L398
        .catch [0] from L8 to L90 using L430
        .catch [0] from L101 to L139 using L430
        .catch [0] from L150 to L387 using L430
L260:   aload_2
L261:   aload_1
L262:   iconst_1
L263:   anewarray java/lang/Object
L266:   dup
L267:   iconst_0
L268:   getstatic Field java/lang/Boolean TRUE Ljava/lang/Boolean;
L271:   aastore
L272:   invokevirtual Method java/lang/reflect/Method invoke (Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
L275:   pop
L276:   goto L280
L279:   astore_3
L280:   bipush -121
L282:   invokestatic Method Animable_Sub3 method918 (B)V
L285:   iconst_1
L286:   invokestatic Method Class79 method788 (Z)V
L289:   aload_0
L290:   bipush -50
L292:   invokevirtual Method GameStub method93 (I)V
L295:   aload_0
L296:   bipush 85
L298:   invokevirtual Method GameStub method99 (I)V
L301:   iconst_4
L302:   invokestatic Method Class300 method3498 (I)LClass234;
L305:   putstatic Field Animable_Sub3_Sub1 aClass234_11017 LClass234;
L308:   getstatic Field Class321 aLong4068 J
L311:   lconst_0
L312:   lcmp
L313:   ifeq L327
L316:   iconst_0
L317:   invokestatic Method Class313 method3650 (Z)J
L320:   getstatic Field Class321 aLong4068 J
L323:   lcmp
L324:   ifge L387
L327:   getstatic Field Animable_Sub3_Sub1 aClass234_11017 LClass234;
L330:   getstatic Field Class171 aLong2071 J
L333:   bipush 75
L335:   invokevirtual Method Class234 method2147 (JI)I
L338:   putstatic Field Class22 anInt431 I
L341:   iconst_0
L342:   istore_3
L343:   iload_3
L344:   iconst_m1
L345:   ixor
L346:   getstatic Field Class22 anInt431 I
L349:   iconst_m1
L350:   ixor
L351:   if_icmple L367
L354:   aload_0
L355:   sipush -15337
L358:   invokespecial Method GameStub method98 (I)V
L361:   iinc 3 1
L364:   goto L343
L367:   aload_0
L368:   bipush -74
L370:   invokespecial Method GameStub method91 (I)V
L373:   getstatic Field Class240 aSignLink2946 LSignLink;
L376:   getstatic Field Node_Sub38_Sub20 aCanvas10309 Ljava/awt/Canvas;
L379:   bipush 102
L381:   invokestatic Method ObjectDefinition method3049 (LSignLink;Ljava/lang/Object;B)V
L384:   goto L308
L387:   aload_0
L388:   sipush 16529
L391:   iconst_1
L392:   invokespecial Method GameStub method84 (IZ)V
L395:   goto L443
        .catch [0] from L398 to L419 using L430
L398:   astore_1
L399:   aload_1
L400:   aload_0
L401:   bipush 10
L403:   invokevirtual Method GameStub method100 (I)Ljava/lang/String;
L406:   bipush -117
L408:   invokestatic Method ClanChat method507 (Ljava/lang/Throwable;Ljava/lang/String;I)V
L411:   aload_0
L412:   ldc "crash"
L414:   bipush 39
L416:   invokevirtual Method GameStub method90 (Ljava/lang/String;B)V
L419:   aload_0
L420:   sipush 16529
L423:   iconst_1
L424:   invokespecial Method GameStub method84 (IZ)V
L427:   goto L443
        .catch [0] from L430 to L432 using L430
L430:   astore 4
L432:   aload_0
L433:   sipush 16529
L436:   iconst_1
L437:   invokespecial Method GameStub method84 (IZ)V
L440:   aload 4
L442:   athrow
L443:   return
L444:   
        .linenumbertable
            L0 320
            L8 323
            L14 324
            L21 325
            L42 326
            L46 327
            L82 328
            L90 379
            L101 331
            L131 332
            L139 379
            L150 336
            L167 337
            L169 338
            L171 339
            L185 340
            L193 341
            L207 342
            L210 344
            L213 345
            L223 346
            L226 347
            L234 348
            L238 351
            L242 352
            L248 353
            L252 355
            L256 356
            L260 358
            L276 361
            L279 359
            L280 363
            L285 364
            L289 365
            L295 366
            L301 367
            L308 368
            L327 369
            L341 370
            L354 371
            L361 370
            L367 372
            L373 373
            L387 379
            L395 380
            L398 375
            L399 376
            L411 377
            L419 379
            L427 380
            L430 379
            L440 380
            L443 382
        .end linenumbertable
    .end code
.end method
```
</details>

<details>
    <summary>OpenRS2 Deob Bytecode</summary>

```
.method public final run : ()V
    .code stack 6 locals 6
L0:     getstatic Field Static695 aString175 Ljava/lang/String;
L3:     ifnull L164
L6:     getstatic Field Static695 aString175 Ljava/lang/String;
L9:     invokevirtual Method java/lang/String toLowerCase ()Ljava/lang/String;
L12:    astore_3
L13:    aload_3
L14:    ldc_w "sun"
L17:    invokevirtual Method java/lang/String indexOf (Ljava/lang/String;)I
L20:    iconst_m1
L21:    ixor
L22:    ifne L40
L25:    aload_3
L26:    ldc_w "apple"
L29:    invokevirtual Method java/lang/String indexOf (Ljava/lang/String;)I
L32:    iconst_m1
L33:    if_icmpeq L112
L36:    goto L40
L39:    athrow
L40:    getstatic Field Static695 aString176 Ljava/lang/String;
L43:    astore 4
L45:    aload 4
L47:    ldc_w "1.1"
L50:    invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L53:    ifne L101
L56:    aload 4
L58:    ldc_w "1.1."
L61:    invokevirtual Method java/lang/String startsWith (Ljava/lang/String;)Z
L64:    ifne L101
L67:    goto L71
L70:    athrow
L71:    aload 4
L73:    ldc_w "1.2"
L76:    invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L79:    ifne L101
L82:    goto L86
L85:    athrow
L86:    aload 4
L88:    ldc_w "1.2."
L91:    invokevirtual Method java/lang/String startsWith (Ljava/lang/String;)Z
L94:    ifeq L164
L97:    goto L101
L100:   athrow
L101:   aload_0
L102:   ldc_w "wrongjava"
L105:   invokevirtual Method Applet_Sub1 method1638 (Ljava/lang/String;)V
L108:   goto L458
L111:   athrow
L112:   aload_3
L113:   ldc_w "ibm"
L116:   invokevirtual Method java/lang/String indexOf (Ljava/lang/String;)I
L119:   iconst_m1
L120:   if_icmpeq L164
L123:   goto L127
L126:   athrow
L127:   getstatic Field Static695 aString176 Ljava/lang/String;
L130:   ifnull L153
L133:   goto L137
L136:   athrow
L137:   getstatic Field Static695 aString176 Ljava/lang/String;
L140:   ldc_w "1.4.2"
L143:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L146:   ifeq L164
L149:   goto L153
L152:   athrow
L153:   aload_0
L154:   ldc_w "wrongjava"
L157:   invokevirtual Method Applet_Sub1 method1638 (Ljava/lang/String;)V
L160:   goto L458
L163:   athrow
L164:   getstatic Field Static695 aString176 Ljava/lang/String;
L167:   ifnull L282
L170:   goto L174
L173:   athrow
L174:   getstatic Field Static695 aString176 Ljava/lang/String;
L177:   ldc_w "1."
L180:   invokevirtual Method java/lang/String startsWith (Ljava/lang/String;)Z
L183:   ifeq L282
L186:   goto L190
L189:   athrow
L190:   iconst_2
L191:   istore_3
L192:   iconst_0
L193:   istore 4
L195:   goto L247
L198:   getstatic Field Static695 aString176 Ljava/lang/String;
L201:   iload_3
L202:   invokevirtual Method java/lang/String charAt (I)C
L205:   goto L209
L208:   athrow
L209:   istore 5
L211:   iload 5
L213:   iconst_m1
L214:   ixor
L215:   bipush -49
L217:   if_icmpgt L261
L220:   iload 5
L222:   bipush 57
L224:   if_icmple L231
L227:   goto L261
L230:   athrow
L231:   iinc 3 1
L234:   iload 5
L236:   bipush 48
L238:   iload 4
L240:   bipush 10
L242:   imul
L243:   isub
L244:   isub
L245:   istore 4
L247:   iload_3
L248:   iconst_m1
L249:   ixor
L250:   getstatic Field Static695 aString176 Ljava/lang/String;
L253:   invokevirtual Method java/lang/String length ()I
L256:   iconst_m1
L257:   ixor
L258:   if_icmpgt L198
L261:   iload 4
L263:   iconst_m1
L264:   ixor
L265:   goto L269
L268:   athrow
L269:   bipush -6
        .catch java/lang/Throwable from L271 to L278 using L281
        .catch java/lang/Throwable from L222 to L230 using L230
        .catch java/lang/Throwable from L195 to L205 using L208
        .catch java/lang/Throwable from L164 to L186 using L189
        .catch java/lang/Throwable from L153 to L170 using L173
        .catch java/lang/Throwable from L140 to L163 using L163
        .catch java/lang/Throwable from L127 to L149 using L152
        .catch java/lang/Throwable from L112 to L133 using L136
        .catch java/lang/Throwable from L101 to L123 using L126
        .catch java/lang/Throwable from L88 to L111 using L111
        .catch java/lang/Throwable from L73 to L97 using L100
        .catch java/lang/Throwable from L58 to L82 using L85
        .catch java/lang/Throwable from L45 to L67 using L70
        .catch java/lang/Throwable from L13 to L36 using L39
        .catch java/lang/Throwable from L247 to L265 using L268
L271:   if_icmpgt L282
L274:   iconst_1
L275:   putstatic Field Static468 aBoolean531 Z
L278:   goto L282
L281:   athrow
L282:   getstatic Field Static151 anApplet_Sub1_1 LApplet_Sub1;
L285:   astore_3
L286:   getstatic Field Static168 anApplet1 Ljava/applet/Applet;
L289:   ifnull L296
L292:   getstatic Field Static168 anApplet1 Ljava/applet/Applet;
L295:   astore_3
L296:   getstatic Field Static695 aMethod1 Ljava/lang/reflect/Method;
L299:   astore 4
L301:   aload 4
L303:   ifnull L327
        .catch java/lang/Throwable from L306 to L323 using L326
L306:   aload 4
L308:   aload_3
L309:   iconst_1
L310:   anewarray java/lang/Object
L313:   dup
L314:   iconst_0
L315:   getstatic Field java/lang/Boolean TRUE Ljava/lang/Boolean;
L318:   aastore
L319:   invokevirtual Method java/lang/reflect/Method invoke (Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
L322:   pop
L323:   goto L327
L326:   pop
L327:   invokestatic Method Static423 method7866 ()V
L330:   invokestatic Method Static150 method2429 ()V
L333:   aload_0
L334:   invokevirtual Method Applet_Sub1 method1641 ()V
L337:   aload_0
L338:   invokevirtual Method Applet_Sub1 method1647 ()V
L341:   invokestatic Method Static575 method7557 ()LClass27;
L344:   putstatic Field Static606 aClass27_1 LClass27;
L347:   goto L414
L350:   getstatic Field Static606 aClass27_1 LClass27;
L353:   getstatic Field Static329 aLong164 J
L356:   invokevirtual Method Class27 method5605 (J)I
L359:   putstatic Field Static33 anInt779 I
L362:   iconst_0
L363:   goto L367
L366:   athrow
L367:   istore 5
        .catch java/lang/Throwable from L369 to L376 using L379
        .catch java/lang/Throwable from L327 to L363 using L366
L369:   goto L383
L372:   aload_0
L373:   invokespecial Method Applet_Sub1 method1646 ()V
L376:   goto L380
L379:   athrow
L380:   iinc 5 1
        .catch java/lang/Throwable from L383 to L399 using L402
L383:   iload 5
L385:   iconst_m1
L386:   ixor
L387:   getstatic Field Static33 anInt779 I
L390:   iconst_m1
L391:   ixor
L392:   if_icmpgt L372
L395:   aload_0
L396:   invokespecial Method Applet_Sub1 method1639 ()V
L399:   goto L403
L402:   athrow
L403:   getstatic Field Static451 aClass392_6 LClass392;
L406:   getstatic Field Static439 aCanvas7 Ljava/awt/Canvas;
L409:   bipush 102
L411:   invokestatic Method Static62 method1312 (LClass392;Ljava/lang/Object;B)V
        .catch java/lang/Throwable from L414 to L429 using L432
        .catch java/lang/ThreadDeath from L0 to L436 using L439
        .catch java/lang/Throwable from L0 to L436 using L442
        .catch [0] from L0 to L458 using L463
L414:   getstatic Field Static610 aLong278 J
L417:   lconst_0
L418:   lcmp
L419:   ifeq L350
L422:   invokestatic Method Static594 method7722 ()J
L425:   getstatic Field Static610 aLong278 J
L428:   lcmp
L429:   goto L433
L432:   athrow
L433:   iflt L350
L436:   goto L458
L439:   astore_3
L440:   aload_3
L441:   athrow
L442:   astore_3
L443:   aload_3
L444:   aload_0
L445:   invokevirtual Method Applet_Sub1 method1648 ()Ljava/lang/String;
L448:   invokestatic Method Static242 method3496 (Ljava/lang/Throwable;Ljava/lang/String;)V
L451:   aload_0
L452:   ldc_w "crash"
L455:   invokevirtual Method Applet_Sub1 method1638 (Ljava/lang/String;)V
L458:   aconst_null
L459:   goto L470
L462:   return
L463:   astore_1
L464:   aconst_null
L465:   goto L479
L468:   aload_1
L469:   athrow
L470:   astore_2
L471:   aload_0
L472:   iconst_1
L473:   invokespecial Method Applet_Sub1 method1632 (Z)V
L476:   goto L462
L479:   astore_2
L480:   aload_0
L481:   iconst_1
L482:   invokespecial Method Applet_Sub1 method1632 (Z)V
L485:   goto L468
L488:   
        .attribute OriginalPcTable b'\x00\xD8\x00\x00\x00\x06\x00\x03\x00\x07\x00\x06\x00\x08\x00\x09\x00\x09\x00\x0C\x00\x0A\x00\x0D\x00\x0B\x00\x11\x00\x0F\x00\x14\x00\x10\x00\x15\x00\x11\x00\x16\x00\x12\x00\x19\x00\x13\x00\x1D\x00\x17\x00\x20\x00\x18\x00\x21\x00\x19\x00\x24\x00\x1A\x00\x27\x00\x1B\x00\x28\x00\x1C\x00\x2B\x00\x1D\x00\x2D\x00\x1E\x00\x32\x00\x22\x00\x35\x00\x23\x00\x38\x00\x24\x00\x3D\x00\x28\x00\x40\x00\x29\x00\x43\x00\x2A\x00\x46\x00\x2B\x00\x47\x00\x2C\x00\x4C\x00\x30\x00\x4F\x00\x31\x00\x52\x00\x32\x00\x55\x00\x33\x00\x56\x00\x34\x00\x5B\x00\x38\x00\x5E\x00\x39\x00\x61\x00\x3A\x00\x64\x00\x3B\x00\x65\x00\x3C\x00\x69\x00\x41\x00\x6C\x00\x43\x00\x6F\x00\x45\x00\x70\x00\x46\x00\x74\x00\x4A\x00\x77\x00\x4B\x00\x78\x00\x4C\x00\x7B\x00\x4D\x00\x7E\x00\x4E\x00\x7F\x00\x4F\x00\x82\x00\x50\x00\x85\x00\x51\x00\x88\x00\x52\x00\x89\x00\x53\x00\x8F\x00\x57\x00\x92\x00\x58\x00\x95\x00\x59\x00\x98\x00\x5A\x00\x99\x00\x5B\x00\x9D\x00\x60\x00\xA0\x00\x62\x00\xA3\x00\x64\x00\xA4\x00\x65\x00\xA7\x00\x66\x00\xAA\x00\x67\x00\xAD\x00\x68\x00\xAE\x00\x69\x00\xB4\x00\x6D\x00\xB7\x00\x6E\x00\xBA\x00\x6F\x00\xBD\x00\x70\x00\xBE\x00\x71\x00\xBF\x00\x72\x00\xC0\x00\x73\x00\xC1\x00\x74\x00\xC3\x00\x76\x00\xC6\x00\x77\x00\xC9\x00\x78\x00\xCA\x00\x79\x00\xCD\x00\x7A\x00\xD0\x00\x7B\x00\xD1\x00\x7C\x00\xD3\x00\x7D\x00\xD5\x00\x7E\x00\xD6\x00\x7F\x00\xD7\x00\x80\x00\xD9\x00\x81\x00\xDC\x00\x82\x00\xDE\x00\x83\x00\xE0\x00\x84\x00\xE3\x00\x86\x00\xE6\x00\x88\x00\xE7\x00\x89\x00\xEA\x00\x8A\x00\xEC\x00\x8B\x00\xEE\x00\x8C\x00\xF0\x00\x8D\x00\xF2\x00\x8E\x00\xF3\x00\x8F\x00\xF4\x00\x90\x00\xF5\x00\x91\x00\xF7\x00\x92\x00\xF8\x00\x93\x00\xF9\x00\x94\x00\xFA\x00\x95\x00\xFD\x00\x96\x01\x00\x00\x97\x01\x01\x00\x98\x01\x02\x00\x99\x01\x05\x00\x9A\x01\x07\x00\x9B\x01\x08\x00\x9C\x01\x09\x00\x9F\x01\x0C\x00\xA0\x01\x0D\x00\xA1\x01\x0F\x00\xA2\x01\x12\x00\xA3\x01\x13\x00\xA4\x01\x16\x00\xA5\x01\x19\x00\xA6\x01\x1A\x00\xA7\x01\x1D\x00\xA8\x01\x1E\x00\xA9\x01\x21\x00\xAA\x01\x24\x00\xAB\x01\x27\x00\xAC\x01\x28\x00\xAD\x01\x2B\x00\xAE\x01\x2D\x00\xAF\x01\x2F\x00\xB0\x01\x32\x00\xB1\x01\x34\x00\xB2\x01\x35\x00\xB3\x01\x36\x00\xB4\x01\x39\x00\xB5\x01\x3A\x00\xB6\x01\x3B\x00\xB7\x01\x3E\x00\xB8\x01\x3F\x00\xB9\x01\x42\x00\xBA\x01\x43\x00\xBB\x01\x46\x00\xBC\x01\x47\x00\xBF\x01\x4A\x00\xC1\x01\x4D\x00\xC2\x01\x4E\x00\xC4\x01\x51\x00\xC5\x01\x52\x00\xC7\x01\x55\x00\xC9\x01\x58\x00\xCA\x01\x5B\x00\xCC\x01\x5E\x00\xCD\x01\x61\x00\xCE\x01\x64\x00\xD0\x01\x67\x00\xD1\x01\x6A\x00\xD2\x01\x6B\x00\xD3\x01\x6E\x00\xD4\x01\x6F\x00\xD5\x01\x71\x00\xD7\x01\x74\x00\xD8\x01\x75\x00\xDA\x01\x78\x00\xDB\x01\x7B\x00\xDC\x01\x7C\x00\xDD\x01\x7F\x00\xDE\x01\x81\x00\xDF\x01\x82\x00\xE0\x01\x83\x00\xE1\x01\x86\x00\xE2\x01\x87\x00\xE3\x01\x88\x00\xE4\x01\x8B\x00\xE5\x01\x8C\x00\xE7\x01\x8F\x00\xEA\x01\x92\x00\xEB\x01\x93\x00\xEC\x01\x96\x00\xED\x01\x99\x00\xEE\x01\x9B\x00\xEF\x01\x9E\x00\xF0\x01\xA1\x00\xF1\x01\xA2\x00\xF2\x01\xA3\x00\xF3\x01\xA6\x00\xF5\x01\xA9\x00\xF6\x01\xAC\x00\xF7\x01\xAD\x00\xFA\x01\xB0\x00\xFB\x01\xB1\x00\xFC\x01\xB4\x00\xFD\x01\xB7\x00\xFE\x01\xB8\x00\xFF\x01\xB9\x01\x00\x01\xBA\x01\x01\x01\xBB\x01\x02\x01\xBC\x01\x03\x01\xBD\x01\x05\x01\xC0\x01\x07\x01\xC3\x01\x08\x01\xC7\x01\x0D\x01\xCA\x01\x0F\x01\xCB\x01\x10\x01\xCE\x01\x11\x01\xCF\x01\x12\x01\xD0\x01\x13\x01\xD1\x01\x14\x01\xD4\x01\x15\x01\xD5\x01\x16\x01\xD6\x01\x24\x01\xD7\x01\x25\x01\xD8\x01\x27\x01\xD9\x01\x28\x01\xDC\x01\x29\x01\xDF\x01\x2A\x01\xE0\x01\x2B\x01\xE1\x01\x2D\x01\xE2\x01\x2E\x01\xE5\x01\x2F\x00\x00'
    .end code
    .runtime invisible annotations
        .annotation Lorg/openrs2/deob/annotation/OriginalMember;
            owner = string "client!kh"
            name = string run
            descriptor = string ()V
        .end annotation
        .annotation Ljava/lang/Override;
        .end annotation
    .end runtime
.end method
```
</details>

# Class114_Sub3

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method <init> (LClass19_Sub2;LClass88;IIII)V couldn't be decompiled.
WARN  - Method O (III)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7509 (I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7495 (IIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method I (I[IIIIZI[I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7514 (I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method P (IIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7515 (IZZ)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7505 (B[B)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method ia (SS)V couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7517 ()V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7488 (LClass114;IIIZ)V couldn't be decompiled.
WARN  - Method H (III)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7506 (I[IIIIIZ)V couldn't be decompiled.
WARN  - Method method7519 (Z)V couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7520 (IILClass73;ZII)Z couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7521 (LClass114_Sub3;LClass114_Sub3;IZZ)LClass114; couldn't be decompiled.
WARN  - Method k (I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7523 (ZZII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7524 (I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7525 (I)V couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7527 (IIIIIIII)Z couldn't be decompiled.
WARN  - Method method7499 (LClass73;IZ)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7528 (I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7529 (IZZ)V couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7481 ()Z couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7530 ()V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7535 (LClass73;LClass8_Sub6;II)V couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method s (I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7536 (ZZII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method aa (SS)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7540 (I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method p (IILClass178;LClass178;III)V couldn't be decompiled.
```
</details>

# Class14

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8827 ([ILjava/lang/String;I[LClass23;I[I[I)V couldn't be decompiled.
WARN  - Method method8831 ([LClass23;IILjava/lang/String;ILClass1;I[I)V
WARN  - Method method8838 (ILjava/lang/String;)V couldn't be decompiled.
```
</details>

<details>
    <summary>Obfuscated Bytecode</summary>

```
.method private final a : ([ILjava/lang/String;I[Lst;I[IZ[I)V
    .code stack 8 locals 22
L0:     getstatic Field client sb I
L3:     istore 21
L5:     iload_3
L6:     aload_0
L7:     getfield Field da m Lve;
L10:    getfield Field ve m I
L13:    isub
L14:    istore_3
L15:    getstatic Field da g I
L18:    iconst_1
L19:    iadd
L20:    putstatic Field da g I
L23:    iconst_m1
L24:    istore 9
L26:    iconst_m1
L27:    istore 10
L29:    iconst_0
L30:    istore 11
L32:    aload_2
L33:    invokevirtual Method java/lang/String length ()I
L36:    istore 12
L38:    iload 7
L40:    iconst_1
L41:    if_icmpeq L53
L44:    bipush -47
L46:    invokestatic Method da a (B)V
L49:    goto L53
L52:    athrow
L53:    iconst_0
L54:    istore 13
L56:    iload 21
L58:    ifeq L817
L61:    aload_2
L62:    iload 13
L64:    invokevirtual Method java/lang/String charAt (I)C
L67:    bipush -81
L69:    invokestatic Method bg a (CB)B
L72:    sipush 255
L75:    iand
L76:    i2c
L77:    istore 14
L79:    iload 14
L81:    bipush 60
L83:    if_icmpne L95
L86:    iload 13
L88:    istore 9
L90:    iload 21
L92:    ifeq L814
L95:    iload 14
L97:    bipush 62
L99:    if_icmpne L514
L102:   goto L106
L105:   athrow
L106:   iload 9
L108:   iconst_m1
L109:   if_icmpeq L514
L112:   goto L116
L115:   athrow
L116:   aload_2
L117:   iconst_1
L118:   iload 9
L120:   iadd
L121:   iload 13
L123:   invokevirtual Method java/lang/String substring (II)Ljava/lang/String;
L126:   astore 15
L128:   iconst_m1
L129:   istore 9
L131:   aload 15
L133:   getstatic Field da z [Ljava/lang/String;
L136:   bipush 27
L138:   aaload
L139:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L142:   ifeq L154
L145:   bipush 60
L147:   istore 14
L149:   iload 21
L151:   ifeq L514
L154:   aload 15
L156:   getstatic Field da z [Ljava/lang/String;
L159:   bipush 25
L161:   aaload
L162:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L165:   ifeq L181
L168:   goto L172
L171:   athrow
L172:   bipush 62
L174:   istore 14
L176:   iload 21
L178:   ifeq L514
L181:   aload 15
L183:   getstatic Field da z [Ljava/lang/String;
L186:   bipush 28
L188:   aaload
L189:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L192:   ifeq L209
L195:   goto L199
L198:   athrow
L199:   sipush 160
L202:   istore 14
L204:   iload 21
L206:   ifeq L514
L209:   aload 15
L211:   getstatic Field da z [Ljava/lang/String;
L214:   bipush 24
L216:   aaload
L217:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L220:   ifeq L237
L223:   goto L227
L226:   athrow
L227:   sipush 173
L230:   istore 14
L232:   iload 21
L234:   ifeq L514
L237:   aload 15
L239:   getstatic Field da z [Ljava/lang/String;
L242:   bipush 29
L244:   aaload
L245:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L248:   ifeq L265
L251:   goto L255
L254:   athrow
L255:   sipush 215
L258:   istore 14
L260:   iload 21
L262:   ifeq L514
L265:   aload 15
L267:   getstatic Field da z [Ljava/lang/String;
L270:   bipush 23
L272:   aaload
L273:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L276:   ifne L509
L279:   goto L283
L282:   athrow
L283:   aload 15
L285:   getstatic Field da z [Ljava/lang/String;
L288:   bipush 30
L290:   aaload
L291:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L294:   ifeq L311
L297:   goto L301
L300:   athrow
L301:   sipush 169
L304:   istore 14
L306:   iload 21
L308:   ifeq L514
L311:   aload 15
L313:   getstatic Field da z [Ljava/lang/String;
L316:   bipush 26
L318:   aaload
L319:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L322:   ifne L499
L325:   goto L329
L328:   athrow
L329:   aload 15
L331:   getstatic Field da z [Ljava/lang/String;
L334:   bipush 22
L336:   aaload
L337:   invokevirtual Method java/lang/String startsWith (Ljava/lang/String;)Z
L340:   ifeq L482
L343:   goto L347
L346:   athrow
L347:   aload_1
L348:   ifnonnull L359
L351:   iconst_0
L352:   istore 16
L354:   iload 21
L356:   ifeq L365
L359:   aload_1
L360:   iload 11
L362:   iaload
L363:   istore 16
L365:   aload 6
L367:   ifnonnull L378
L370:   iconst_0
L371:   istore 17
L373:   iload 21
L375:   ifeq L385
L378:   aload 6
L380:   iload 11
L382:   iaload
L383:   istore 17
L385:   iinc 11 1
L388:   aload 15
L390:   iconst_4
L391:   invokevirtual Method java/lang/String substring (I)Ljava/lang/String;
L394:   iconst_m1
L395:   invokestatic Method uh a (Ljava/lang/String;I)I
L398:   istore 18
L400:   aload 4
L402:   iload 18
L404:   aaload
L405:   astore 19
        .catch java/lang/Exception from L407 to L420 using L420
        .catch java/lang/Exception from L311 to L343 using L346
        .catch java/lang/Exception from L306 to L325 using L328
        .catch java/lang/Exception from L265 to L297 using L300
        .catch java/lang/Exception from L260 to L279 using L282
        .catch java/lang/Exception from L232 to L251 using L254
        .catch java/lang/Exception from L204 to L223 using L226
        .catch java/lang/Exception from L176 to L195 using L198
        .catch java/lang/Exception from L149 to L168 using L171
        .catch java/lang/Exception from L95 to L112 using L115
        .catch java/lang/Exception from L90 to L102 using L105
        .catch java/lang/Exception from L38 to L49 using L52
        .catch java/lang/Exception from L347 to L473 using L476
L407:   aload 8
L409:   ifnonnull L421
L412:   aload 19
L414:   invokevirtual Method st a ()I
L417:   goto L426
L420:   athrow
L421:   aload 8
L423:   iload 18
L425:   iaload
L426:   istore 20
L428:   aload 19
L430:   iload 16
L432:   iload 5
L434:   iadd
L435:   iload 17
L437:   iload 20
L439:   ineg
L440:   iadd
L441:   iload_3
L442:   aload_0
L443:   getfield Field da m Lve;
L446:   getfield Field ve m I
L449:   iadd
L450:   iadd
L451:   iconst_1
L452:   iconst_0
L453:   iconst_1
L454:   invokevirtual Method st a (IIIII)V
L457:   iconst_m1
L458:   istore 10
L460:   iload 5
L462:   aload 4
L464:   iload 18
L466:   aaload
L467:   invokevirtual Method st b ()I
L470:   iadd
L471:   istore 5
L473:   goto L814
L476:   pop
L477:   iload 21
L479:   ifeq L814
L482:   aload_0
L483:   bipush -119
L485:   aload 15
L487:   invokespecial Method da a (ILjava/lang/String;)V
L490:   iload 21
L492:   ifeq L814
L495:   goto L499
L498:   athrow
L499:   sipush 174
L502:   istore 14
L504:   iload 21
L506:   ifeq L514
L509:   sipush 8364
L512:   istore 14
L514:   iload 9
L516:   iconst_m1
L517:   if_icmpne L814
L520:   iload 10
L522:   iconst_m1
L523:   ixor
L524:   ifeq L550
L527:   goto L531
L530:   athrow
L531:   iload 5
L533:   aload_0
L534:   getfield Field da m Lve;
L537:   iload 14
L539:   iload 10
L541:   sipush 255
L544:   invokevirtual Method ve a (CII)I
L547:   iadd
L548:   istore 5
L550:   aload_1
L551:   ifnonnull L562
L554:   iconst_0
L555:   istore 15
L557:   iload 21
L559:   ifeq L568
L562:   aload_1
L563:   iload 11
L565:   iaload
L566:   istore 15
L568:   aload 6
L570:   ifnonnull L581
L573:   iconst_0
L574:   istore 16
L576:   iload 21
L578:   ifeq L588
L581:   aload 6
L583:   iload 11
L585:   iaload
L586:   istore 16
L588:   iload 14
L590:   bipush 32
L592:   if_icmpeq L659
L595:   getstatic Field cba B I
L598:   ldc -16777216
L600:   iand
L601:   ifeq L635
L604:   goto L608
L607:   athrow
L608:   aload_0
L609:   iload 14
L611:   iconst_1
L612:   iload 5
L614:   iadd
L615:   iload 15
L617:   iadd
L618:   iload 16
L620:   iload_3
L621:   iconst_m1
L622:   isub
L623:   iadd
L624:   getstatic Field cba B I
L627:   iconst_1
L628:   invokevirtual Method da fa (CIIIZ)V
L631:   goto L635
L634:   athrow
L635:   aload_0
L636:   iload 14
L638:   iload 5
L640:   iload 15
L642:   iadd
L643:   iload 16
L645:   iload_3
L646:   iadd
L647:   getstatic Field us m I
L650:   iconst_0
L651:   invokevirtual Method da fa (CIIIZ)V
L654:   iload 21
L656:   ifeq L700
L659:   getstatic Field bea i I
L662:   ifle L700
L665:   goto L669
L668:   athrow
L669:   getstatic Field rk r I
L672:   getstatic Field bea i I
L675:   iadd
L676:   putstatic Field rk r I
L679:   iload 5
L681:   getstatic Field rk r I
L684:   ldc 78431592
L686:   ishr
L687:   iadd
L688:   istore 5
L690:   getstatic Field rk r I
L693:   sipush 255
L696:   iand
L697:   putstatic Field rk r I
L700:   iinc 11 1
L703:   aload_0
L704:   getfield Field da m Lve;
L707:   iload 14
L709:   iload 7
L711:   ifeq L719
L714:   iconst_0
L715:   goto L720
L718:   athrow
L719:   iconst_1
L720:   invokevirtual Method ve a (IZ)I
L723:   istore 17
L725:   getstatic Field ua c I
L728:   iconst_m1
L729:   ixor
L730:   ifeq L767
L733:   aload_0
L734:   getfield Field da i Lha;
L737:   ldc2_w 7e-1
L740:   aload_0
L741:   getfield Field da m Lve;
L744:   getfield Field ve m I
L747:   i2d
L748:   dmul
L749:   d2i
L750:   iload_3
L751:   iadd
L752:   getstatic Field ua c I
L755:   iload 5
L757:   iconst_0
L758:   iload 17
L760:   invokevirtual Method ha a (IIIZI)V
L763:   goto L767
L766:   athrow
        .catch java/lang/Exception from L767 to L799 using L802
        .catch java/lang/Exception from L725 to L763 using L766
        .catch java/lang/Exception from L700 to L718 using L718
        .catch java/lang/Exception from L635 to L665 using L668
        .catch java/lang/Exception from L595 to L631 using L634
        .catch java/lang/Exception from L588 to L604 using L607
        .catch java/lang/Exception from L514 to L527 using L530
        .catch java/lang/Exception from L476 to L495 using L498
        .catch java/lang/RuntimeException from L5 to L824 using L825
L767:   getstatic Field wba d I
L770:   iconst_m1
L771:   ixor
L772:   ifeq L803
L775:   aload_0
L776:   getfield Field da i Lha;
L779:   aload_0
L780:   getfield Field da m Lve;
L783:   getfield Field ve m I
L786:   iload_3
L787:   iadd
L788:   getstatic Field wba d I
L791:   iload 5
L793:   iconst_0
L794:   iload 17
L796:   invokevirtual Method ha a (IIIZI)V
L799:   goto L803
L802:   athrow
L803:   iload 5
L805:   iload 17
L807:   iadd
L808:   istore 5
L810:   iload 14
L812:   istore 10
L814:   iinc 13 1
L817:   iload 12
L819:   iload 13
L821:   if_icmpgt L61
L824:   return
L825:   astore 9
L827:   aload 9
L829:   new java/lang/StringBuffer
L832:   dup
L833:   getstatic Field da z [Ljava/lang/String;
L836:   bipush 31
L838:   aaload
L839:   invokespecial Method java/lang/StringBuffer <init> (Ljava/lang/String;)V
L842:   aload_1
L843:   ifnull L855
L846:   getstatic Field da z [Ljava/lang/String;
L849:   iconst_1
L850:   aaload
L851:   goto L860
L854:   athrow
L855:   getstatic Field da z [Ljava/lang/String;
L858:   iconst_0
L859:   aaload
L860:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L863:   bipush 44
L865:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L868:   aload_2
L869:   ifnull L881
L872:   getstatic Field da z [Ljava/lang/String;
L875:   iconst_1
L876:   aaload
L877:   goto L886
L880:   athrow
L881:   getstatic Field da z [Ljava/lang/String;
L884:   iconst_0
L885:   aaload
L886:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L889:   bipush 44
L891:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L894:   iload_3
L895:   invokevirtual Method java/lang/StringBuffer append (I)Ljava/lang/StringBuffer;
L898:   bipush 44
L900:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L903:   aload 4
L905:   ifnull L917
L908:   getstatic Field da z [Ljava/lang/String;
L911:   iconst_1
L912:   aaload
L913:   goto L922
L916:   athrow
L917:   getstatic Field da z [Ljava/lang/String;
L920:   iconst_0
L921:   aaload
L922:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L925:   bipush 44
L927:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L930:   iload 5
L932:   invokevirtual Method java/lang/StringBuffer append (I)Ljava/lang/StringBuffer;
L935:   bipush 44
L937:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L940:   aload 6
L942:   ifnull L954
L945:   getstatic Field da z [Ljava/lang/String;
L948:   iconst_1
L949:   aaload
L950:   goto L959
L953:   athrow
L954:   getstatic Field da z [Ljava/lang/String;
L957:   iconst_0
L958:   aaload
        .catch java/lang/Exception from L959 to L990 using L990
        .catch java/lang/Exception from L922 to L953 using L953
        .catch java/lang/Exception from L886 to L916 using L916
        .catch java/lang/Exception from L860 to L880 using L880
        .catch java/lang/Exception from L827 to L854 using L854
L959:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L962:   bipush 44
L964:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L967:   iload 7
L969:   invokevirtual Method java/lang/StringBuffer append (Z)Ljava/lang/StringBuffer;
L972:   bipush 44
L974:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L977:   aload 8
L979:   ifnull L991
L982:   getstatic Field da z [Ljava/lang/String;
L985:   iconst_1
L986:   aaload
L987:   goto L996
L990:   athrow
L991:   getstatic Field da z [Ljava/lang/String;
L994:   iconst_0
L995:   aaload
L996:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L999:   bipush 41
L1001:  invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L1004:  invokevirtual Method java/lang/StringBuffer toString ()Ljava/lang/String;
L1007:  invokestatic Method hd a (Ljava/lang/Throwable;Ljava/lang/String;)Lfl;
L1010:  athrow
L1011:  
    .end code
.end method
```
</details>

<details>
    <summary>2011 Deob Bytecode</summary>

```
.method private final method529 : ([ILjava/lang/String;I[LGLSprite;I[IZ[I)V
    .code stack 6 locals 21
L0:     iload_3
L1:     aload_0
L2:     getfield Field Class52 aClass357_789 LClass357;
L5:     getfield Field Class357 anInt4430 I
L8:     isub
L9:     istore_3
L10:    getstatic Field Class52 anInt786 I
L13:    iconst_1
L14:    iadd
L15:    putstatic Field Class52 anInt786 I
L18:    iconst_m1
L19:    istore 9
L21:    iconst_m1
L22:    istore 10
L24:    iconst_0
L25:    istore 11
L27:    aload_2
L28:    invokevirtual Method java/lang/String length ()I
L31:    istore 12
L33:    iload 7
L35:    iconst_1
L36:    if_icmpeq L44
L39:    bipush -47
L41:    invokestatic Method Class52 method532 (B)V
L44:    iconst_0
L45:    istore 13
L47:    iload 12
L49:    iload 13
L51:    if_icmple L678
L54:    aload_2
L55:    iload 13
L57:    invokevirtual Method java/lang/String charAt (I)C
L60:    bipush -81
L62:    invokestatic Method Class26 method312 (CB)B
L65:    sipush 255
L68:    iand
L69:    i2c
L70:    istore 14
L72:    iload 14
L74:    bipush 60
L76:    if_icmpne L86
L79:    iload 13
L81:    istore 9
L83:    goto L672
L86:    iload 14
L88:    bipush 62
L90:    if_icmpne L403
L93:    iload 9
L95:    iconst_m1
L96:    if_icmpeq L403
L99:    aload_2
L100:   iconst_1
L101:   iload 9
L103:   iadd
L104:   iload 13
L106:   invokevirtual Method java/lang/String substring (II)Ljava/lang/String;
L109:   astore 15
L111:   iconst_m1
L112:   istore 9
L114:   aload 15
L116:   ldc "lt"
L118:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L121:   ifeq L131
L124:   bipush 60
L126:   istore 14
L128:   goto L403
L131:   aload 15
L133:   ldc "gt"
L135:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L138:   ifeq L148
L141:   bipush 62
L143:   istore 14
L145:   goto L403
L148:   aload 15
L150:   ldc "nbsp"
L152:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L155:   ifeq L166
L158:   sipush 160
L161:   istore 14
L163:   goto L403
L166:   aload 15
L168:   ldc "shy"
L170:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L173:   ifeq L184
L176:   sipush 173
L179:   istore 14
L181:   goto L403
L184:   aload 15
L186:   ldc "times"
L188:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L191:   ifeq L202
L194:   sipush 215
L197:   istore 14
L199:   goto L403
L202:   aload 15
L204:   ldc "euro"
L206:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L209:   ifne L398
L212:   aload 15
L214:   ldc "copy"
L216:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L219:   ifeq L230
L222:   sipush 169
L225:   istore 14
L227:   goto L403
L230:   aload 15
L232:   ldc "reg"
L234:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L237:   ifne L390
L240:   aload 15
L242:   ldc "img="
L244:   invokevirtual Method java/lang/String startsWith (Ljava/lang/String;)Z
L247:   ifeq L379
        .catch java/lang/Exception from L250 to L371 using L374
L250:   aload_1
L251:   ifnonnull L260
L254:   iconst_0
L255:   istore 16
L257:   goto L266
L260:   aload_1
L261:   iload 11
L263:   iaload
L264:   istore 16
L266:   aload 6
L268:   ifnonnull L277
L271:   iconst_0
L272:   istore 17
L274:   goto L284
L277:   aload 6
L279:   iload 11
L281:   iaload
L282:   istore 17
L284:   iinc 11 1
L287:   aload 15
L289:   iconst_4
L290:   invokevirtual Method java/lang/String substring (I)Ljava/lang/String;
L293:   iconst_m1
L294:   invokestatic Method Class350 method3998 (Ljava/lang/String;I)I
L297:   istore 18
L299:   aload 4
L301:   iload 18
L303:   aaload
L304:   astore 19
L306:   aload 8
L308:   ifnonnull L319
L311:   aload 19
L313:   invokevirtual Method GLSprite method1186 ()I
L316:   goto L324
L319:   aload 8
L321:   iload 18
L323:   iaload
L324:   istore 20
L326:   aload 19
L328:   iload 16
L330:   iload 5
L332:   iadd
L333:   iload 17
L335:   iload 20
L337:   ineg
L338:   iadd
L339:   iload_3
L340:   aload_0
L341:   getfield Field Class52 aClass357_789 LClass357;
L344:   getfield Field Class357 anInt4430 I
L347:   iadd
L348:   iadd
L349:   iconst_1
L350:   iconst_0
L351:   iconst_1
L352:   invokevirtual Method GLSprite method1191 (IIIII)V
L355:   iconst_m1
L356:   istore 10
L358:   iload 5
L360:   aload 4
L362:   iload 18
L364:   aaload
L365:   invokevirtual Method GLSprite method1197 ()I
L368:   iadd
L369:   istore 5
L371:   goto L672
L374:   astore 16
L376:   goto L672
L379:   aload_0
L380:   bipush -119
L382:   aload 15
L384:   invokespecial Method Class52 method540 (ILjava/lang/String;)V
L387:   goto L672
L390:   sipush 174
L393:   istore 14
L395:   goto L403
L398:   sipush 8364
L401:   istore 14
L403:   iload 9
L405:   iconst_m1
L406:   if_icmpne L672
L409:   iload 10
L411:   iconst_m1
L412:   ixor
L413:   ifeq L435
L416:   iload 5
L418:   aload_0
L419:   getfield Field Class52 aClass357_789 LClass357;
L422:   iload 14
L424:   iload 10
L426:   sipush 255
L429:   invokevirtual Method Class357 method4026 (CII)I
L432:   iadd
L433:   istore 5
L435:   aload_1
L436:   ifnonnull L445
L439:   iconst_0
L440:   istore 15
L442:   goto L451
L445:   aload_1
L446:   iload 11
L448:   iaload
L449:   istore 15
L451:   aload 6
L453:   ifnonnull L462
L456:   iconst_0
L457:   istore 16
L459:   goto L469
L462:   aload 6
L464:   iload 11
L466:   iaload
L467:   istore 16
L469:   iload 14
L471:   bipush 32
L473:   if_icmpeq L530
L476:   getstatic Field CacheNode_Sub4 anInt9465 I
L479:   ldc -16777216
L481:   iand
L482:   ifeq L508
L485:   aload_0
L486:   iload 14
L488:   iconst_1
L489:   iload 5
L491:   iadd
L492:   iload 15
L494:   iadd
L495:   iload 16
L497:   iload_3
L498:   iconst_m1
L499:   isub
L500:   iadd
L501:   getstatic Field CacheNode_Sub4 anInt9465 I
L504:   iconst_1
L505:   invokevirtual Method Class52 fa (CIIIZ)V
L508:   aload_0
L509:   iload 14
L511:   iload 5
L513:   iload 15
L515:   iadd
L516:   iload 16
L518:   iload_3
L519:   iadd
L520:   getstatic Field Class270_Sub2_Sub2 anInt10558 I
L523:   iconst_0
L524:   invokevirtual Method Class52 fa (CIIIZ)V
L527:   goto L567
L530:   getstatic Field Class25 anInt446 I
L533:   ifle L567
L536:   getstatic Field Class150_Sub3 anInt8970 I
L539:   getstatic Field Class25 anInt446 I
L542:   iadd
L543:   putstatic Field Class150_Sub3 anInt8970 I
L546:   iload 5
L548:   getstatic Field Class150_Sub3 anInt8970 I
L551:   bipush 8
L553:   ishr
L554:   iadd
L555:   istore 5
L557:   getstatic Field Class150_Sub3 anInt8970 I
L560:   sipush 255
L563:   iand
L564:   putstatic Field Class150_Sub3 anInt8970 I
L567:   iinc 11 1
L570:   aload_0
L571:   getfield Field Class52 aClass357_789 LClass357;
L574:   iload 14
L576:   iload 7
L578:   ifne L585
L581:   iconst_1
L582:   goto L586
L585:   iconst_0
L586:   invokevirtual Method Class357 method4027 (IZ)I
L589:   istore 17
L591:   getstatic Field Class339 anInt4204 I
L594:   iconst_m1
L595:   ixor
L596:   ifeq L629
L599:   aload_0
L600:   getfield Field Class52 aGraphicsToolkit799 LGraphicsToolkit;
L603:   ldc2_w 7e-1
L606:   aload_0
L607:   getfield Field Class52 aClass357_789 LClass357;
L610:   getfield Field Class357 anInt4430 I
L613:   i2d
L614:   dmul
L615:   d2i
L616:   iload_3
L617:   iadd
L618:   getstatic Field Class339 anInt4204 I
L621:   iload 5
L623:   iconst_0
L624:   iload 17
L626:   invokevirtual Method GraphicsToolkit method1242 (IIIZI)V
L629:   getstatic Field Class370 anInt4568 I
L632:   iconst_m1
L633:   ixor
L634:   ifeq L661
L637:   aload_0
L638:   getfield Field Class52 aGraphicsToolkit799 LGraphicsToolkit;
L641:   aload_0
L642:   getfield Field Class52 aClass357_789 LClass357;
L645:   getfield Field Class357 anInt4430 I
L648:   iload_3
L649:   iadd
L650:   getstatic Field Class370 anInt4568 I
L653:   iload 5
L655:   iconst_0
L656:   iload 17
L658:   invokevirtual Method GraphicsToolkit method1242 (IIIZI)V
L661:   iload 5
L663:   iload 17
L665:   iadd
L666:   istore 5
L668:   iload 14
L670:   istore 10
L672:   iinc 13 1
L675:   goto L47
L678:   return
L679:   
        .linenumbertable
            L0 87
            L10 88
            L18 89
            L21 90
            L24 91
            L27 92
            L33 93
            L39 94
            L44 96
            L54 97
            L72 98
            L79 99
            L86 101
            L99 102
            L111 103
            L114 104
            L124 105
            L131 106
            L141 107
            L148 108
            L158 109
            L166 110
            L176 111
            L184 112
            L194 113
            L202 114
            L212 115
            L222 116
            L230 118
            L240 119
            L250 122
            L254 123
            L260 125
            L266 128
            L271 129
            L277 131
            L284 133
            L287 134
            L299 135
            L306 136
            L326 137
            L355 138
            L358 139
            L371 142
            L374 140
            L376 142
            L379 144
            L387 146
            L390 148
            L398 151
            L403 154
            L409 155
            L416 156
            L435 159
            L439 160
            L445 162
            L451 165
            L456 166
            L462 168
            L469 170
            L476 171
            L485 172
            L508 174
            L530 175
            L536 176
            L546 177
            L557 178
            L567 180
            L570 181
            L591 182
            L599 183
            L629 185
            L637 186
            L661 188
            L668 189
            L672 96
            L678 193
        .end linenumbertable
    .end code
.end method
```
</details>

<details>
    <summary>OpenRS2 Deob Bytecode</summary>

```
.method private method8827 : ([ILjava/lang/String;I[LClass23;I[I[I)V
    .code stack 6 locals 20
L0:     iload_3
L1:     aload_0
L2:     getfield Field Class14 aClass383_12 LClass383;
L5:     getfield Field Class383 anInt10054 I
L8:     isub
L9:     istore_3
L10:    iconst_m1
L11:    istore 8
L13:    iconst_m1
L14:    istore 9
L16:    iconst_0
L17:    istore 10
L19:    aload_2
L20:    invokevirtual Method java/lang/String length ()I
L23:    istore 11
L25:    goto L29
L28:    athrow
L29:    iconst_0
L30:    istore 12
L32:    goto L707
L35:    aload_2
L36:    iload 12
L38:    invokevirtual Method java/lang/String charAt (I)C
L41:    invokestatic Method Static42 method1028 (C)B
L44:    sipush 255
L47:    iand
L48:    i2c
L49:    istore 13
L51:    iload 13
L53:    bipush 60
L55:    if_icmpne L65
L58:    iload 12
L60:    istore 8
L62:    goto L704
L65:    iload 13
L67:    bipush 62
L69:    if_icmpne L422
L72:    goto L76
L75:    athrow
L76:    iload 8
L78:    iconst_m1
L79:    if_icmpeq L422
L82:    goto L86
L85:    athrow
L86:    aload_2
L87:    iconst_1
L88:    iload 8
L90:    iadd
L91:    iload 12
L93:    invokevirtual Method java/lang/String substring (II)Ljava/lang/String;
L96:    astore 14
L98:    iconst_m1
L99:    istore 8
L101:   aload 14
L103:   ldc "lt"
L105:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L108:   ifeq L118
L111:   bipush 60
L113:   istore 13
L115:   goto L422
L118:   aload 14
L120:   ldc "gt"
L122:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L125:   ifeq L139
L128:   goto L132
L131:   athrow
L132:   bipush 62
L134:   istore 13
L136:   goto L422
L139:   aload 14
L141:   ldc "nbsp"
L143:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L146:   ifeq L161
L149:   goto L153
L152:   athrow
L153:   sipush 160
L156:   istore 13
L158:   goto L422
L161:   aload 14
L163:   ldc "shy"
L165:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L168:   ifeq L183
L171:   goto L175
L174:   athrow
L175:   sipush 173
L178:   istore 13
L180:   goto L422
L183:   aload 14
L185:   ldc "times"
L187:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L190:   ifeq L205
L193:   goto L197
L196:   athrow
L197:   sipush 215
L200:   istore 13
L202:   goto L422
L205:   aload 14
L207:   ldc "euro"
L209:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L212:   ifne L417
L215:   goto L219
L218:   athrow
L219:   aload 14
L221:   ldc "copy"
L223:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L226:   ifeq L241
L229:   goto L233
L232:   athrow
L233:   sipush 169
L236:   istore 13
L238:   goto L422
L241:   aload 14
L243:   ldc "reg"
L245:   invokevirtual Method java/lang/String equals (Ljava/lang/Object;)Z
L248:   ifne L409
L251:   goto L255
L254:   athrow
L255:   aload 14
L257:   ldc "img="
L259:   invokevirtual Method java/lang/String startsWith (Ljava/lang/String;)Z
L262:   ifeq L397
L265:   goto L269
L268:   athrow
L269:   aload_1
L270:   ifnonnull L279
L273:   iconst_0
L274:   istore 15
L276:   goto L285
L279:   aload_1
L280:   iload 10
L282:   iaload
L283:   istore 15
L285:   aload 6
L287:   ifnonnull L296
L290:   iconst_0
L291:   istore 16
L293:   goto L303
L296:   aload 6
L298:   iload 10
L300:   iaload
L301:   istore 16
L303:   iinc 10 1
L306:   aload 14
L308:   iconst_4
L309:   invokevirtual Method java/lang/String substring (I)Ljava/lang/String;
L312:   invokestatic Method Static653 method8480 (Ljava/lang/String;)I
L315:   istore 17
L317:   aload 4
L319:   iload 17
L321:   aaload
L322:   astore 18
        .catch java/lang/Exception from L324 to L337 using L337
        .catch java/lang/Exception from L241 to L265 using L268
        .catch java/lang/Exception from L238 to L251 using L254
        .catch java/lang/Exception from L205 to L229 using L232
        .catch java/lang/Exception from L202 to L215 using L218
        .catch java/lang/Exception from L180 to L193 using L196
        .catch java/lang/Exception from L158 to L171 using L174
        .catch java/lang/Exception from L136 to L149 using L152
        .catch java/lang/Exception from L115 to L128 using L131
        .catch java/lang/Exception from L65 to L82 using L85
        .catch java/lang/Exception from L62 to L72 using L75
        .catch java/lang/Exception from L25 to L28 using L28
        .catch java/lang/Exception from L269 to L390 using L393
L324:   aload 7
L326:   ifnonnull L338
L329:   aload 18
L331:   invokevirtual Method Class23 method8199 ()I
L334:   goto L343
L337:   athrow
L338:   aload 7
L340:   iload 17
L342:   iaload
L343:   istore 19
L345:   aload 18
L347:   iload 15
L349:   iload 5
L351:   iadd
L352:   iload 16
L354:   iload 19
L356:   ineg
L357:   iadd
L358:   iload_3
L359:   aload_0
L360:   getfield Field Class14 aClass383_12 LClass383;
L363:   getfield Field Class383 anInt10054 I
L366:   iadd
L367:   iadd
L368:   iconst_1
L369:   iconst_0
L370:   iconst_1
L371:   invokevirtual Method Class23 method8204 (IIIII)V
L374:   iconst_m1
L375:   istore 9
L377:   iload 5
L379:   aload 4
L381:   iload 17
L383:   aaload
L384:   invokevirtual Method Class23 method8210 ()I
L387:   iadd
L388:   istore 5
L390:   goto L704
L393:   pop
L394:   goto L704
L397:   aload_0
L398:   bipush -119
L400:   aload 14
L402:   invokespecial Method Class14 method8838 (ILjava/lang/String;)V
L405:   goto L704
L408:   athrow
L409:   sipush 174
L412:   istore 13
L414:   goto L422
L417:   sipush 8364
L420:   istore 13
L422:   iload 8
L424:   iconst_m1
L425:   if_icmpne L704
L428:   iload 9
L430:   iconst_m1
L431:   ixor
L432:   ifeq L455
L435:   goto L439
L438:   athrow
L439:   iload 5
L441:   aload_0
L442:   getfield Field Class14 aClass383_12 LClass383;
L445:   iload 13
L447:   iload 9
L449:   invokevirtual Method Class383 method8744 (CI)I
L452:   iadd
L453:   istore 5
L455:   aload_1
L456:   ifnonnull L465
L459:   iconst_0
L460:   istore 14
L462:   goto L471
L465:   aload_1
L466:   iload 10
L468:   iaload
L469:   istore 14
L471:   aload 6
L473:   ifnonnull L482
L476:   iconst_0
L477:   istore 15
L479:   goto L489
L482:   aload 6
L484:   iload 10
L486:   iaload
L487:   istore 15
L489:   iload 13
L491:   bipush 32
L493:   if_icmpeq L558
L496:   getstatic Field Static66 anInt1543 I
L499:   ldc -16777216
L501:   iand
L502:   ifeq L536
L505:   goto L509
L508:   athrow
L509:   aload_0
L510:   iload 13
L512:   iconst_1
L513:   iload 5
L515:   iadd
L516:   iload 14
L518:   iadd
L519:   iload 15
L521:   iload_3
L522:   iconst_m1
L523:   isub
L524:   iadd
L525:   getstatic Field Static66 anInt1543 I
L528:   iconst_1
L529:   invokevirtual Method Class14 fa (CIIIZ)V
L532:   goto L536
L535:   athrow
L536:   aload_0
L537:   iload 13
L539:   iload 5
L541:   iload 14
L543:   iadd
L544:   iload 15
L546:   iload_3
L547:   iadd
L548:   getstatic Field Static664 anInt9827 I
L551:   iconst_0
L552:   invokevirtual Method Class14 fa (CIIIZ)V
L555:   goto L599
L558:   getstatic Field Static39 anInt926 I
L561:   ifle L599
L564:   goto L568
L567:   athrow
L568:   getstatic Field Static563 anInt3196 I
L571:   getstatic Field Static39 anInt926 I
L574:   iadd
L575:   putstatic Field Static563 anInt3196 I
L578:   iload 5
L580:   getstatic Field Static563 anInt3196 I
L583:   bipush 8
L585:   ishr
L586:   iadd
L587:   istore 5
L589:   getstatic Field Static563 anInt3196 I
L592:   sipush 255
L595:   iand
L596:   putstatic Field Static563 anInt3196 I
L599:   iinc 10 1
L602:   aload_0
L603:   getfield Field Class14 aClass383_12 LClass383;
L606:   iload 13
L608:   goto L612
L611:   athrow
L612:   invokevirtual Method Class383 method8745 (I)I
L615:   istore 16
L617:   getstatic Field Static639 anInt10926 I
L620:   iconst_m1
L621:   ixor
L622:   ifeq L658
L625:   aload_0
L626:   getfield Field Class14 aClass19_16 LClass19;
L629:   ldc2_w 7e-1
L632:   aload_0
L633:   getfield Field Class14 aClass383_12 LClass383;
L636:   getfield Field Class383 anInt10054 I
L639:   i2d
L640:   dmul
L641:   d2i
L642:   iload_3
L643:   iadd
L644:   getstatic Field Static639 anInt10926 I
L647:   iload 5
L649:   iload 16
L651:   invokevirtual Method Class19 method7998 (IIII)V
L654:   goto L658
L657:   athrow
        .catch java/lang/Exception from L658 to L689 using L692
        .catch java/lang/Exception from L617 to L654 using L657
        .catch java/lang/Exception from L599 to L611 using L611
        .catch java/lang/Exception from L536 to L564 using L567
        .catch java/lang/Exception from L496 to L532 using L535
        .catch java/lang/Exception from L489 to L505 using L508
        .catch java/lang/Exception from L422 to L435 using L438
        .catch java/lang/Exception from L393 to L408 using L408
        .catch java/lang/RuntimeException from L0 to L714 using L715
L658:   getstatic Field Static704 anInt10538 I
L661:   iconst_m1
L662:   ixor
L663:   ifeq L693
L666:   aload_0
L667:   getfield Field Class14 aClass19_16 LClass19;
L670:   aload_0
L671:   getfield Field Class14 aClass383_12 LClass383;
L674:   getfield Field Class383 anInt10054 I
L677:   iload_3
L678:   iadd
L679:   getstatic Field Static704 anInt10538 I
L682:   iload 5
L684:   iload 16
L686:   invokevirtual Method Class19 method7998 (IIII)V
L689:   goto L693
L692:   athrow
L693:   iload 5
L695:   iload 16
L697:   iadd
L698:   istore 5
L700:   iload 13
L702:   istore 9
L704:   iinc 12 1
L707:   iload 11
L709:   iload 12
L711:   if_icmpgt L35
L714:   return
L715:   astore 8
L717:   aload 8
L719:   new java/lang/StringBuffer
L722:   dup
L723:   ldc "da.BA("
L725:   invokespecial Method java/lang/StringBuffer <init> (Ljava/lang/String;)V
L728:   aload_1
L729:   ifnull L738
L732:   ldc "{...}"
L734:   goto L740
L737:   athrow
L738:   ldc "null"
L740:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L743:   bipush 44
L745:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L748:   aload_2
L749:   ifnull L758
L752:   ldc "{...}"
L754:   goto L760
L757:   athrow
L758:   ldc "null"
L760:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L763:   bipush 44
L765:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L768:   iload_3
L769:   invokevirtual Method java/lang/StringBuffer append (I)Ljava/lang/StringBuffer;
L772:   bipush 44
L774:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L777:   aload 4
L779:   ifnull L788
L782:   ldc "{...}"
L784:   goto L790
L787:   athrow
L788:   ldc "null"
L790:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L793:   bipush 44
L795:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L798:   iload 5
L800:   invokevirtual Method java/lang/StringBuffer append (I)Ljava/lang/StringBuffer;
L803:   bipush 44
L805:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L808:   aload 6
L810:   ifnull L819
L813:   ldc "{...}"
L815:   goto L821
L818:   athrow
L819:   ldc "null"
        .catch java/lang/Exception from L821 to L848 using L848
        .catch java/lang/Exception from L790 to L818 using L818
        .catch java/lang/Exception from L760 to L787 using L787
        .catch java/lang/Exception from L740 to L757 using L757
        .catch java/lang/Exception from L717 to L737 using L737
L821:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L824:   bipush 44
L826:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L829:   iconst_1
L830:   invokevirtual Method java/lang/StringBuffer append (Z)Ljava/lang/StringBuffer;
L833:   bipush 44
L835:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L838:   aload 7
L840:   ifnull L849
L843:   ldc "{...}"
L845:   goto L851
L848:   athrow
L849:   ldc "null"
L851:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L854:   bipush 41
L856:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L859:   invokevirtual Method java/lang/StringBuffer toString ()Ljava/lang/String;
L862:   invokestatic Method Static233 method3380 (Ljava/lang/Throwable;Ljava/lang/String;)LRuntimeException_Sub1;
L865:   athrow
L866:   
        .attribute OriginalPcTable b'\x01\x89\x00\x00\x00\x02\x00\x01\x00\x03\x00\x02\x00\x04\x00\x05\x00\x05\x00\x08\x00\x06\x00\x09\x00\x07\x00\x0A\x00\x0C\x00\x0B\x00\x0D\x00\x0D\x00\x0E\x00\x0E\x00\x0F\x00\x10\x00\x10\x00\x11\x00\x11\x00\x13\x00\x12\x00\x14\x00\x13\x00\x17\x00\x14\x00\x1C\x00\x1B\x00\x1D\x00\x1C\x00\x1E\x00\x1D\x00\x20\x00\x1F\x00\x23\x00\x20\x00\x24\x00\x21\x00\x26\x00\x22\x00\x29\x00\x24\x00\x2C\x00\x25\x00\x2F\x00\x26\x00\x30\x00\x27\x00\x31\x00\x28\x00\x33\x00\x29\x00\x35\x00\x2A\x00\x37\x00\x2B\x00\x3A\x00\x2C\x00\x3C\x00\x2D\x00\x3E\x00\x2F\x00\x41\x00\x30\x00\x43\x00\x31\x00\x45\x00\x32\x00\x48\x00\x33\x00\x4B\x00\x34\x00\x4C\x00\x35\x00\x4E\x00\x36\x00\x4F\x00\x37\x00\x52\x00\x38\x00\x55\x00\x39\x00\x56\x00\x3A\x00\x57\x00\x3B\x00\x58\x00\x3C\x00\x5A\x00\x3D\x00\x5B\x00\x3E\x00\x5D\x00\x3F\x00\x60\x00\x40\x00\x62\x00\x41\x00\x63\x00\x42\x00\x65\x00\x43\x00\x69\x00\x47\x00\x6C\x00\x48\x00\x6F\x00\x49\x00\x71\x00\x4A\x00\x73\x00\x4C\x00\x76\x00\x4D\x00\x7A\x00\x51\x00\x7D\x00\x52\x00\x80\x00\x53\x00\x83\x00\x54\x00\x84\x00\x55\x00\x86\x00\x56\x00\x88\x00\x58\x00\x8B\x00\x59\x00\x8F\x00\x5D\x00\x92\x00\x5E\x00\x95\x00\x5F\x00\x98\x00\x60\x00\x99\x00\x61\x00\x9C\x00\x62\x00\x9E\x00\x64\x00\xA1\x00\x65\x00\xA5\x00\x69\x00\xA8\x00\x6A\x00\xAB\x00\x6B\x00\xAE\x00\x6C\x00\xAF\x00\x6D\x00\xB2\x00\x6E\x00\xB4\x00\x70\x00\xB7\x00\x71\x00\xBB\x00\x75\x00\xBE\x00\x76\x00\xC1\x00\x77\x00\xC4\x00\x78\x00\xC5\x00\x79\x00\xC8\x00\x7A\x00\xCA\x00\x7C\x00\xCD\x00\x7D\x00\xD1\x00\x81\x00\xD4\x00\x82\x00\xD7\x00\x83\x00\xDA\x00\x84\x00\xDB\x00\x85\x00\xDF\x00\x89\x00\xE2\x00\x8A\x00\xE5\x00\x8B\x00\xE8\x00\x8C\x00\xE9\x00\x8D\x00\xEC\x00\x8E\x00\xEE\x00\x90\x00\xF1\x00\x91\x00\xF5\x00\x95\x00\xF8\x00\x96\x00\xFB\x00\x97\x00\xFE\x00\x98\x00\xFF\x00\x99\x01\x03\x00\x9D\x01\x06\x00\x9E\x01\x09\x00\x9F\x01\x0C\x00\xA0\x01\x0D\x00\xA1\x01\x0E\x00\xA2\x01\x11\x00\xA3\x01\x12\x00\xA4\x01\x14\x00\xA6\x01\x17\x00\xA7\x01\x18\x00\xA8\x01\x1A\x00\xA9\x01\x1B\x00\xAA\x01\x1D\x00\xAB\x01\x1F\x00\xAC\x01\x22\x00\xAD\x01\x23\x00\xAE\x01\x25\x00\xB0\x01\x28\x00\xB1\x01\x2A\x00\xB2\x01\x2C\x00\xB3\x01\x2D\x00\xB4\x01\x2F\x00\xB5\x01\x32\x00\xB6\x01\x34\x00\xB7\x01\x35\x00\xB8\x01\x38\x00\xBA\x01\x3B\x00\xBB\x01\x3D\x00\xBC\x01\x3F\x00\xBD\x01\x41\x00\xBE\x01\x42\x00\xBF\x01\x44\x00\xC0\x01\x46\x00\xC1\x01\x49\x00\xC2\x01\x4B\x00\xC3\x01\x4E\x00\xC4\x01\x51\x00\xC5\x01\x52\x00\xC6\x01\x54\x00\xC7\x01\x56\x00\xC8\x01\x57\x00\xC9\x01\x59\x00\xCA\x01\x5B\x00\xCB\x01\x5D\x00\xCC\x01\x5F\x00\xCD\x01\x60\x00\xCE\x01\x62\x00\xCF\x01\x64\x00\xD0\x01\x65\x00\xD1\x01\x66\x00\xD2\x01\x67\x00\xD3\x01\x68\x00\xD4\x01\x6B\x00\xD5\x01\x6E\x00\xD6\x01\x6F\x00\xD7\x01\x70\x00\xD8\x01\x71\x00\xD9\x01\x72\x00\xDA\x01\x73\x00\xDB\x01\x76\x00\xDC\x01\x77\x00\xDD\x01\x79\x00\xDE\x01\x7B\x00\xDF\x01\x7D\x00\xE0\x01\x7F\x00\xE1\x01\x80\x00\xE2\x01\x83\x00\xE3\x01\x84\x00\xE4\x01\x86\x00\xE5\x01\x89\x00\xE6\x01\x8A\x00\xE8\x01\x8D\x00\xE9\x01\x8E\x00\xEA\x01\x90\x00\xEB\x01\x92\x00\xEC\x01\x95\x00\xEE\x01\x98\x00\xF0\x01\x99\x00\xF1\x01\x9C\x00\xF2\x01\x9E\x00\xF4\x01\xA1\x00\xF5\x01\xA4\x00\xF6\x01\xA6\x00\xF7\x01\xA8\x00\xF8\x01\xA9\x00\xF9\x01\xAC\x00\xFA\x01\xAE\x00\xFB\x01\xAF\x00\xFC\x01\xB0\x00\xFD\x01\xB3\x00\xFE\x01\xB6\x00\xFF\x01\xB7\x01\x00\x01\xB9\x01\x01\x01\xBA\x01\x02\x01\xBD\x01\x03\x01\xBF\x01\x04\x01\xC1\x01\x06\x01\xC4\x01\x07\x01\xC5\x01\x08\x01\xC7\x01\x09\x01\xC8\x01\x0A\x01\xCB\x01\x0B\x01\xCC\x01\x0C\x01\xCE\x01\x0E\x01\xD1\x01\x0F\x01\xD2\x01\x10\x01\xD4\x01\x11\x01\xD5\x01\x12\x01\xD7\x01\x13\x01\xD9\x01\x14\x01\xDC\x01\x15\x01\xDD\x01\x16\x01\xDF\x01\x18\x01\xE2\x01\x19\x01\xE4\x01\x1A\x01\xE6\x01\x1B\x01\xE7\x01\x1C\x01\xE9\x01\x1D\x01\xEB\x01\x1E\x01\xED\x01\x1F\x01\xF0\x01\x20\x01\xF3\x01\x21\x01\xF5\x01\x22\x01\xF6\x01\x23\x01\xF9\x01\x24\x01\xFC\x01\x25\x01\xFD\x01\x26\x01\xFE\x01\x27\x02\x00\x01\x28\x02\x01\x01\x29\x02\x03\x01\x2A\x02\x04\x01\x2B\x02\x06\x01\x2C\x02\x07\x01\x2D\x02\x09\x01\x2E\x02\x0A\x01\x2F\x02\x0B\x01\x30\x02\x0C\x01\x31\x02\x0D\x01\x32\x02\x10\x01\x33\x02\x11\x01\x34\x02\x14\x01\x35\x02\x17\x01\x36\x02\x18\x01\x37\x02\x19\x01\x38\x02\x1B\x01\x39\x02\x1D\x01\x3A\x02\x1F\x01\x3B\x02\x20\x01\x3C\x02\x22\x01\x3D\x02\x23\x01\x3E\x02\x24\x01\x3F\x02\x27\x01\x40\x02\x28\x01\x41\x02\x2B\x01\x43\x02\x2E\x01\x44\x02\x31\x01\x45\x02\x34\x01\x46\x02\x37\x01\x47\x02\x38\x01\x48\x02\x3B\x01\x49\x02\x3E\x01\x4A\x02\x3F\x01\x4B\x02\x42\x01\x4C\x02\x44\x01\x4D\x02\x49\x01\x4F\x02\x4A\x01\x50\x02\x4B\x01\x51\x02\x4D\x01\x52\x02\x50\x01\x53\x02\x53\x01\x54\x02\x54\x01\x55\x02\x57\x01\x56\x02\x5A\x01\x57\x02\x5B\x01\x58\x02\x5E\x01\x59\x02\x60\x01\x5D\x02\x63\x01\x5E\x02\x64\x01\x60\x02\x67\x01\x61\x02\x69\x01\x62\x02\x6C\x01\x63\x02\x6D\x01\x64\x02\x6E\x01\x65\x02\x71\x01\x66\x02\x72\x01\x67\x02\x75\x01\x68\x02\x78\x01\x69\x02\x79\x01\x6A\x02\x7C\x01\x6B\x02\x7F\x01\x6C\x02\x80\x01\x6D\x02\x81\x01\x6E\x02\x82\x01\x6F\x02\x83\x01\x70\x02\x84\x01\x71\x02\x87\x01\x72\x02\x89\x01\x74\x02\x8B\x01\x75\x02\x8E\x01\x76\x02\x91\x01\x77\x02\x92\x01\x78\x02\x95\x01\x79\x02\x96\x01\x7A\x02\x97\x01\x7B\x02\x9A\x01\x7C\x02\x9B\x01\x7D\x02\x9E\x01\x7E\x02\x9F\x01\x7F\x02\xA2\x01\x80\x02\xA5\x01\x81\x02\xA6\x01\x82\x02\xA7\x01\x83\x02\xAA\x01\x84\x02\xAC\x01\x86\x02\xAE\x01\x87\x02\xB1\x01\x88\x02\xB4\x01\x89\x02\xB5\x01\x8A\x02\xB7\x01\x8B\x02\xB9\x01\x8C\x02\xBA\x01\x8D\x02\xBC\x01\x8E\x02\xBE\x01\x8F\x02\xC0\x01\x90\x02\xC3\x01\x91\x02\xC5\x01\x92\x02\xC7\x01\x93\x02\xCA\x01\x94\x02\xCB\x01\x95\x02\xCD\x01\x96\x02\xCF\x01\x97\x02\xD2\x01\x98\x02\xD5\x01\x9C\x02\xD8\x01\x9D\x02\xD9\x01\x9E\x02\xDE\x01\xA2\x02\xE1\x01\xA3\x02\xE4\x01\xA7\x02\xE7\x01\xA8\x02\xE9\x01\xA9\x02\xEC\x01\xAA\x02\xED\x01\xAB\x02\xF2\x01\xAF\x02\xF5\x01\xB0\x02\xF8\x01\xB4\x02\xFB\x01\xB5\x02\xFD\x01\xB6\x03\x00\x01\xB7\x03\x01\x01\xB8\x03\x04\x01\xB9\x03\x06\x01\xBA\x03\x09\x01\xBB\x03\x0B\x01\xBC\x03\x10\x01\xC0\x03\x13\x01\xC1\x03\x16\x01\xC5\x03\x19\x01\xC6\x03\x1B\x01\xC7\x03\x1E\x01\xC8\x03\x20\x01\xC9\x03\x23\x01\xCA\x03\x25\x01\xCB\x03\x28\x01\xCC\x03\x2A\x01\xCD\x03\x2F\x01\xD1\x03\x32\x01\xD2\x03\x35\x01\xD6\x03\x38\x01\xD7\x03\x3A\x01\xD8\x03\x3E\x01\xDA\x03\x41\x01\xDB\x03\x43\x01\xDC\x03\x46\x01\xDD\x03\x48\x01\xDE\x03\x4D\x01\xE2\x03\x50\x01\xE3\x03\x53\x01\xE7\x03\x56\x01\xE8\x03\x58\x01\xE9\x03\x5B\x01\xEA\x03\x5E\x01\xEB\x03\x61\x01\xEC\x00\x00'
    .end code
    .runtime invisible annotations
        .annotation Lorg/openrs2/deob/annotation/OriginalMember;
            owner = string "client!da"
            name = string a
            descriptor = string "([ILjava/lang/String;I[Lclient!st;I[IZ[I)V"
        .end annotation
    .end runtime
    .runtime invisible paramannotations
        .paramannotation
            .annotation Lorg/openrs2/deob/annotation/OriginalArg;
                value = int 0
            .end annotation
        .end paramannotation
        .paramannotation
            .annotation Lorg/openrs2/deob/annotation/OriginalArg;
                value = int 1
            .end annotation
        .end paramannotation
        .paramannotation
            .annotation Lorg/openrs2/deob/annotation/OriginalArg;
                value = int 2
            .end annotation
        .end paramannotation
        .paramannotation
            .annotation Lorg/openrs2/deob/annotation/OriginalArg;
                value = int 3
            .end annotation
        .end paramannotation
        .paramannotation
            .annotation Lorg/openrs2/deob/annotation/OriginalArg;
                value = int 4
            .end annotation
        .end paramannotation
        .paramannotation
            .annotation Lorg/openrs2/deob/annotation/OriginalArg;
                value = int 5
            .end annotation
        .end paramannotation
        .paramannotation
            .annotation Lorg/openrs2/deob/annotation/OriginalArg;
                value = int 7
            .end annotation
        .end paramannotation
    .end runtime
    .methodparameters
        [0]
        [0]
        [0]
        [0]
        [0]
        [0]
        [0]
    .end methodparameters
.end method
```
</details>

# Class148

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method3166 (LClass19;)V couldn't be decompiled.
```
</details>

<details>
    <summary>Obfuscated Bytecode</summary>

```
.method private final a : (ILha;)V
    .code stack 9 locals 7
L0:     iload_1
L1:     ifeq L15
L4:     aload_0
L5:     bipush -82
L7:     aconst_null
L8:     invokespecial Method gm a (ILha;)V
L11:    goto L15
L14:    athrow
L15:    getstatic Field mba E Lsb;
L18:    astore_3
L19:    aload_3
L20:    iload_1
L21:    iconst_m1
L22:    ixor
L23:    aload_0
L24:    getfield Field gm B I
L27:    invokevirtual Method sb b (II)Z
L30:    istore 4
L32:    iload 4
L34:    ifeq L138
L37:    aload_2
L38:    ldc 16777215
L40:    fconst_0
L41:    fconst_0
L42:    fconst_1
L43:    fconst_0
L44:    fconst_0
L45:    invokevirtual Method ha ZA (IFFFFF)V
L48:    aload_0
L49:    getfield Field gm B I
L52:    iload_1
L53:    bipush 7
L55:    iadd
L56:    iconst_0
L57:    getstatic Field mba E Lsb;
L60:    invokestatic Method dp a (IIILsb;)Ldv;
L63:    astore 5
L65:    aload_0
L66:    aload_2
L67:    aload 5
L69:    ldc 1099776
L71:    iconst_0
L72:    sipush 255
L75:    iconst_1
L76:    invokevirtual Method ha a (Ldv;IIII)Lka;
L79:    putfield Field gm C Lka;
L82:    aload_0
L83:    getfield Field gm C Lka;
L86:    invokevirtual Method ka b ()[B
L89:    astore 6
        .catch java/lang/Exception from L91 to L125 using L128
        .catch java/lang/Exception from L15 to L134 using L137
        .catch java/lang/RuntimeException from L0 to L146 using L147
L91:    aload 6
L93:    ifnull L129
L96:    aload_0
L97:    aload 6
L99:    arraylength
L100:   newarray byte
L102:   putfield Field gm n [B
L105:   aload 6
L107:   iconst_0
L108:   aload_0
L109:   getfield Field gm n [B
L112:   iconst_0
L113:   aload 6
L115:   arraylength
L116:   invokestatic Method si a ([BI[BII)V
L119:   getstatic Field client sb I
L122:   ifeq L138
L125:   goto L129
L128:   athrow
L129:   aload_0
L130:   aconst_null
L131:   putfield Field gm n [B
L134:   goto L138
L137:   pop
L138:   getstatic Field gm b I
L141:   iconst_1
L142:   iadd
L143:   putstatic Field gm b I
L146:   return
L147:   astore_3
        .catch java/lang/Exception from L148 to L183 using L183
        .catch java/lang/Exception from L0 to L11 using L14
L148:   aload_3
L149:   new java/lang/StringBuffer
L152:   dup
L153:   getstatic Field gm L [Ljava/lang/String;
L156:   bipush 8
L158:   aaload
L159:   invokespecial Method java/lang/StringBuffer <init> (Ljava/lang/String;)V
L162:   iload_1
L163:   invokevirtual Method java/lang/StringBuffer append (I)Ljava/lang/StringBuffer;
L166:   bipush 44
L168:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L171:   aload_2
L172:   ifnull L184
L175:   getstatic Field gm L [Ljava/lang/String;
L178:   iconst_2
L179:   aaload
L180:   goto L189
L183:   athrow
L184:   getstatic Field gm L [Ljava/lang/String;
L187:   iconst_1
L188:   aaload
L189:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L192:   bipush 41
L194:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L197:   invokevirtual Method java/lang/StringBuffer toString ()Ljava/lang/String;
L200:   invokestatic Method hd a (Ljava/lang/Throwable;Ljava/lang/String;)Lfl;
L203:   athrow
L204:   
    .end code
.end method
```
</details>

<details>
    <summary>2011 Deob Bytecode</summary>

```
.method private final method1223 : (ILGraphicsToolkit;)V
    .code stack 7 locals 7
L0:     iload_1
L1:     ifeq L11
L4:     aload_0
L5:     bipush -82
L7:     aconst_null
L8:     invokespecial Method Class119 method1223 (ILGraphicsToolkit;)V
        .catch java/lang/Exception from L11 to L123 using L126
L11:    getstatic Field Class188_Sub2_Sub2 aClass302_9361 LClass302;
L14:    astore_3
L15:    aload_3
L16:    iload_1
L17:    iconst_m1
L18:    ixor
L19:    aload_0
L20:    getfield Field Class119 anInt1501 I
L23:    invokevirtual Method Class302 method3536 (II)Z
L26:    istore 4
L28:    iload 4
L30:    ifeq L123
L33:    aload_2
L34:    ldc 16777215
L36:    fconst_0
L37:    fconst_0
L38:    fconst_1
L39:    fconst_0
L40:    fconst_0
L41:    invokevirtual Method GraphicsToolkit ZA (IFFFFF)V
L44:    aload_0
L45:    getfield Field Class119 anInt1501 I
L48:    iload_1
L49:    bipush 7
L51:    iadd
L52:    iconst_0
L53:    getstatic Field Class188_Sub2_Sub2 aClass302_9361 LClass302;
L56:    invokestatic Method Renderer method3448 (IIILClass302;)LModel;
L59:    astore 5
L61:    aload_0
L62:    aload_2
L63:    aload 5
L65:    ldc 1099776
L67:    iconst_0
L68:    sipush 255
L71:    iconst_1
L72:    invokevirtual Method GraphicsToolkit a (LModel;IIII)LDrawableModel;
L75:    putfield Field Class119 aDrawableModel1504 LDrawableModel;
L78:    aload_0
L79:    getfield Field Class119 aDrawableModel1504 LDrawableModel;
L82:    invokevirtual Method DrawableModel method627 ()[B
L85:    astore 6
L87:    aload 6
L89:    ifnull L118
L92:    aload_0
L93:    aload 6
L95:    arraylength
L96:    newarray byte
L98:    putfield Field Class119 aByteArray1487 [B
L101:   aload 6
L103:   iconst_0
L104:   aload_0
L105:   getfield Field Class119 aByteArray1487 [B
L108:   iconst_0
L109:   aload 6
L111:   arraylength
L112:   invokestatic Method Class311 method3608 ([BI[BII)V
L115:   goto L123
L118:   aload_0
L119:   aconst_null
L120:   putfield Field Class119 aByteArray1487 [B
L123:   goto L127
L126:   astore_3
L127:   getstatic Field Class119 anInt1513 I
L130:   iconst_1
L131:   iadd
L132:   putstatic Field Class119 anInt1513 I
L135:   return
L136:   
        .linenumbertable
            L0 191
            L4 192
            L11 195
            L15 196
            L28 197
            L33 198
            L44 199
            L61 200
            L78 201
            L87 202
            L92 203
            L101 204
            L118 206
            L123 211
            L126 209
            L127 212
            L135 213
        .end linenumbertable
    .end code
.end method
```
</details>

<details>
    <summary>OpenRS2 Deob Bytecode</summary>

```
.method private method3166 : (LClass19;)V
    .code stack 7 locals 6
L0:     goto L4
L3:     athrow
L4:     getstatic Field Static391 aClass332_80 LClass332;
L7:     astore_2
L8:     aload_2
L9:     aload_0
L10:    getfield Field Class148 anInt3524 I
L13:    invokevirtual Method Class332 method7614 (I)Z
L16:    istore_3
L17:    iload_3
L18:    ifeq L112
L21:    aload_1
L22:    ldc 16777215
L24:    fconst_0
L25:    fconst_0
L26:    fconst_1
L27:    fconst_0
L28:    fconst_0
L29:    invokevirtual Method Class19 ZA (IFFFFF)V
L32:    aload_0
L33:    getfield Field Class148 anInt3524 I
L36:    getstatic Field Static391 aClass332_80 LClass332;
L39:    invokestatic Method Static123 method2201 (ILClass332;)LClass88;
L42:    astore 4
L44:    aload_0
L45:    aload_1
L46:    aload 4
L48:    ldc_w 1099776
L51:    iconst_0
L52:    sipush 255
L55:    iconst_1
L56:    invokevirtual Method Class19 method7959 (LClass88;IIII)LClass114;
L59:    putfield Field Class148 aClass114_2 LClass114;
L62:    aload_0
L63:    getfield Field Class148 aClass114_2 LClass114;
L66:    invokevirtual Method Class114 method7496 ()[B
L69:    astore 5
        .catch java/lang/Exception from L71 to L102 using L102
        .catch java/lang/Exception from L4 to L108 using L111
        .catch java/lang/RuntimeException from L0 to L112 using L113
L71:    aload 5
L73:    ifnull L103
L76:    aload_0
L77:    aload 5
L79:    arraylength
L80:    newarray byte
L82:    putfield Field Class148 aByteArray35 [B
L85:    aload 5
L87:    iconst_0
L88:    aload_0
L89:    getfield Field Class148 aByteArray35 [B
L92:    iconst_0
L93:    aload 5
L95:    arraylength
L96:    invokestatic Method Static740 method7701 ([BI[BII)V
L99:    goto L112
L102:   athrow
L103:   aload_0
L104:   aconst_null
L105:   putfield Field Class148 aByteArray35 [B
L108:   goto L112
L111:   pop
L112:   return
L113:   astore_2
        .catch java/lang/Exception from L114 to L143 using L143
        .catch java/lang/Exception from L0 to L3 using L3
L114:   aload_2
L115:   new java/lang/StringBuffer
L118:   dup
L119:   ldc_w "gm.A("
L122:   invokespecial Method java/lang/StringBuffer <init> (Ljava/lang/String;)V
L125:   iconst_0
L126:   invokevirtual Method java/lang/StringBuffer append (I)Ljava/lang/StringBuffer;
L129:   bipush 44
L131:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L134:   aload_1
L135:   ifnull L144
L138:   ldc "{...}"
L140:   goto L146
L143:   athrow
L144:   ldc "null"
L146:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L149:   bipush 41
L151:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L154:   invokevirtual Method java/lang/StringBuffer toString ()Ljava/lang/String;
L157:   invokestatic Method Static233 method3380 (Ljava/lang/Throwable;Ljava/lang/String;)LRuntimeException_Sub1;
L160:   athrow
L161:   
        .attribute OriginalPcTable b'\x00\x4D\x00\x03\x00\x07\x00\x04\x00\x08\x00\x07\x00\x09\x00\x08\x00\x0A\x00\x09\x00\x0E\x00\x0A\x00\x0F\x00\x0D\x00\x10\x00\x10\x00\x11\x00\x11\x00\x12\x00\x12\x00\x13\x00\x15\x00\x14\x00\x16\x00\x15\x00\x18\x00\x16\x00\x19\x00\x17\x00\x1A\x00\x18\x00\x1B\x00\x19\x00\x1C\x00\x1A\x00\x1D\x00\x1B\x00\x20\x00\x1C\x00\x21\x00\x1D\x00\x24\x00\x22\x00\x27\x00\x23\x00\x2A\x00\x24\x00\x2C\x00\x25\x00\x2D\x00\x26\x00\x2E\x00\x27\x00\x30\x00\x28\x00\x33\x00\x29\x00\x34\x00\x2A\x00\x37\x00\x2B\x00\x38\x00\x2C\x00\x3B\x00\x2D\x00\x3E\x00\x2E\x00\x3F\x00\x2F\x00\x42\x00\x30\x00\x45\x00\x31\x00\x47\x00\x32\x00\x49\x00\x33\x00\x4C\x00\x34\x00\x4D\x00\x35\x00\x4F\x00\x36\x00\x50\x00\x37\x00\x52\x00\x38\x00\x55\x00\x39\x00\x57\x00\x3A\x00\x58\x00\x3B\x00\x59\x00\x3C\x00\x5C\x00\x3D\x00\x5D\x00\x3E\x00\x5F\x00\x3F\x00\x60\x00\x40\x00\x63\x00\x42\x00\x66\x00\x44\x00\x67\x00\x45\x00\x68\x00\x46\x00\x69\x00\x47\x00\x6C\x00\x48\x00\x6F\x00\x49\x00\x70\x00\x4E\x00\x71\x00\x4F\x00\x72\x00\x50\x00\x73\x00\x51\x00\x76\x00\x52\x00\x7A\x00\x56\x00\x7E\x00\x58\x00\x81\x00\x59\x00\x83\x00\x5A\x00\x86\x00\x5B\x00\x87\x00\x5C\x00\x8C\x00\x60\x00\x8F\x00\x61\x00\x92\x00\x65\x00\x95\x00\x66\x00\x97\x00\x67\x00\x9A\x00\x68\x00\x9D\x00\x69\x00\xA0\x00\x6A\x00\x00'
    .end code
    .runtime invisible annotations
        .annotation Lorg/openrs2/deob/annotation/OriginalMember;
            owner = string "client!gm"
            name = string a
            descriptor = string "(ILclient!ha;)V"
        .end annotation
    .end runtime
    .runtime invisible paramannotations
        .paramannotation
            .annotation Lorg/openrs2/deob/annotation/OriginalArg;
                value = int 1
            .end annotation
        .end paramannotation
    .end runtime
    .methodparameters
        [0]
    .end methodparameters
.end method
```
</details>

# Class174

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method run ()V couldn't be decompiled.
```
</details>

# Class178_Sub3

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7877 (III[[ZZI)V couldn't be decompiled.
WARN  - Method method7168 (IIZLClass401;LClass221;[I[I[I[II)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method U (II[I[I[I[I[I[I[I[IIIIZ)V couldn't be decompiled.
WARN  - Method method7170 (IIII[[ZLClass401;LClass221;[I[I)V couldn't be decompiled.
WARN  - Method method7171 (IIII[[ZLClass401;LClass221;[I[I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7172 (IILClass221;[I[I[I[II)V couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7884 (III[[ZZII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7880 (IIII[[Z)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7878 (II[I[I[I[I[I[I[I[I[I[I[IIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7173 (IIZLClass401;LClass221;[I[I[I[II)V couldn't be decompiled.
```
</details>

# Class183

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method4098 (I[I)V couldn't be decompiled.
```
</details>

# Class19_Sub1

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method8029 (Ljava/awt/Canvas;II)V couldn't be decompiled.
```
</details>

# Class19_Sub1_Sub2

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Inconsistency found while splitting protected range
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method <init> (Ljaggl/OpenGL;Ljava/awt/Canvas;JLInterface4;LClass332;I)V couldn't be decompiled.
```
</details>

# Class19_Sub2

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7972 (IIIIILClass1;II)V couldn't be decompiled.
WARN  - Method method7954 (IIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8026 (Ljava/awt/Canvas;)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method3783 (IIIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method ya ()V couldn't be decompiled.
WARN  - Method method7974 (LClass232;I)V couldn't be decompiled.
WARN  - Method method3784 (LClass8_Sub4_Sub2;IIII)V couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method F (II)V couldn't be decompiled.
WARN  - Method za (IIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method aa (IIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7942 (Ljava/awt/Canvas;II)V couldn't be decompiled.
WARN  - Method method8001 ()V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method P (IIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method U (IIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method3788 (I)[I couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method8002 (IIIIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8018 ([Ljava/awt/Rectangle;III)V couldn't be decompiled.
WARN  - Method method3790 (IIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method da (III[I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method HA (IIII[I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7965 ([IIIIZ)LClass23; couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method3791 (IIIIIIIIII)V couldn't be decompiled.
WARN  - Method method7971 (IIIIZ)LClass23; couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7958 (IIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method3792 (I)[I couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method3794 (IIIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7982 (II)V couldn't be decompiled.
WARN  - Method method8017 (LClass383;[LClass409;Z)LClass14; couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method Q (IIIIII[BII)V couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7949 (IIIIILClass1;IIIII)V couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method3796 (I)Z couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method3797 (IIIIIIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method3798 (I)Z couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8029 (Ljava/awt/Canvas;II)V couldn't be decompiled.
WARN  - Method method8028 (LClass232;)V couldn't be decompiled.
```
</details>

# Class19_Sub3

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method <init> (Ljava/awt/Canvas;LInterface4;I)V couldn't be decompiled.
WARN  - Method method8029 (Ljava/awt/Canvas;II)V couldn't be decompiled.
WARN  - Method method7004 ()I couldn't be decompiled.
```
</details>

# Class23_Sub1

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method8207 (FFFFFFII)V couldn't be decompiled.
```
</details>

# Class23_Sub1_Sub1

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method <init> (LClass19_Sub2;[IIIIIZ)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8214 (IIIIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8215 (IIIIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8202 (IILClass1;II)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8216 (I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method8217 ([I[III)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8197 (IIIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8204 (IIIII)V couldn't be decompiled.
INFO  - Decompiling Class23_Sub1_Sub2
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8204 (IIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8216 (I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8214 (IIIIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8217 ([I[III)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8202 (IILClass1;II)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8197 (IIIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8215 (IIIIIIII)V couldn't be decompiled.
```
</details>

# Class23_Sub1_Sub3

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8204 (IIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method8217 ([I[III)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8216 (I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8215 (IIIIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8214 (IIIIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8202 (IILClass1;II)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8197 (IIIIIII)V couldn't be decompiled.
```
</details>

# Class245

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method5566 (II[BI)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method5568 (II[B)V couldn't be decompiled.
```
</details>

# Class255

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method <init> ([BLClass2_Sub44;)V couldn't be decompiled.
```
</details>

# Class297

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Inconsistency found while splitting protected range
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method6631 ()Z couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method6634 (ZLClass265;)V couldn't be decompiled.
```
</details>

# Class2_Sub34

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method5109 (LClass2_Sub21;)V couldn't be decompiled.
```
</details>

# Class2_Sub43

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method <init> (ZLClass392;)V couldn't be decompiled.
```
</details>

# Class302

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method6768 (LClass2_Sub21;[B)V couldn't be decompiled.
```
</details>

# Class318

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Inconsistency found while splitting protected range
WARN  - Method method7217 (LClass232;ILClass19_Sub1;)V couldn't be decompiled.
```
</details>

# Class329

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method7548 (LClass19;Ljava/awt/Font;Ljava/awt/FontMetrics;CIZ)V couldn't be decompiled.
```
</details>

# Class364

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8356 ()Z couldn't be decompiled.
```
</details>

# Class366

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method run ()V couldn't be decompiled.
```
</details>

# Class376

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method8472 (Z)V couldn't be decompiled.
```
</details>

# Class383

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method8747 ([Ljava/lang/String;[II[LClass23;Ljava/lang/String;)I couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method8749 (I[LClass23;Ljava/lang/String;)I couldn't be decompiled.
WARN  - Method method8750 (Ljava/lang/String;[LClass23;I)Ljava/lang/String; couldn't be decompiled.
```
</details>

# Class392

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method <init> (ILjava/lang/String;IZ)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method run ()V couldn't be decompiled.
```
</details>

# Class42

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method1080 (LClass19_Sub3;LClass232;I)V couldn't be decompiled.
```
</details>

# Class46

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method1103 ()V couldn't be decompiled.
```
</details>

# Class47_Sub1

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method6658 (II)LClass2_Sub2_Sub17; couldn't be decompiled.
```
</details>

# Class56

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method3594 ()V couldn't be decompiled.
```
</details>

# Class9

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method126 (I)[B couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Inconsistency found while splitting protected range
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method128 ([BIIZ)Z couldn't be decompiled.
```
</details>

# Static104

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method2026 (LClass8_Sub2_Sub1;Z)Z couldn't be decompiled.
```
</details>

# Static143

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method2370 (I)Z couldn't be decompiled.
WARN  - Method method2375 (II)V couldn't be decompiled.
WARN  - Method method2376 (LClass19;[III[I[I)V couldn't be decompiled.
```
</details>

# Static169

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Irreducible statement cannot be decomposed!
WARN  - Method method2632 ()LClass13; couldn't be decompiled.
```
</details>

# Static170

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method2634 ([B)LClass23; couldn't be decompiled.
```
</details>

# Static178

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Inconsistency found while splitting protected range
WARN  - Method method6697 (LClass2_Sub21;)V couldn't be decompiled.
```
</details>

# Static21

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8050 (LClass19;IIIIZZ)V couldn't be decompiled.
```
</details>

# Static233

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method3381 (IZZLjava/lang/String;)V couldn't be decompiled.
```
</details>

# Static234

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method3392 ()V couldn't be decompiled.
```
</details>

# Static238

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method3451 (LClass153;)Z couldn't be decompiled.
```
</details>

# Static242

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Irreducible statement cannot be decomposed!
WARN  - Method method3496 (Ljava/lang/Throwable;Ljava/lang/String;)V couldn't be decompiled.
```
</details>

# Static287

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method4100 (IIII[[[B[I[I[I[I[IIBIIZIIZ)V couldn't be decompiled.
```
</details>

# Static292

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method4189 ()V couldn't be decompiled.
```
</details>

# Static319

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method4575 (Z)V couldn't be decompiled.
```
</details>

# Static320

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Irreducible statement cannot be decomposed!
WARN  - Method method4585 (J)V couldn't be decompiled.
```
</details>

# Static328

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method4631 ()V couldn't be decompiled.
```
</details>

# Static330

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method4866 (Ljagdx/D3DPRESENT_PARAMETERS;ILjagdx/IDirect3D;II)Z couldn't be decompiled.
```
</details>

# Static363

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method9189 ()V couldn't be decompiled.
```
</details>

# Static368

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method6241 ([Ljava/lang/String;)V couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method6242 (II)I couldn't be decompiled.
```
</details>

# Static369

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method5260 ()V couldn't be decompiled.
```
</details>

# Static424

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Irreducible statement cannot be decomposed!
WARN  - Method method5764 ()V couldn't be decompiled.
```
</details>

# Static435

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method5824 (ILjava/lang/String;)Z couldn't be decompiled.
```
</details>

# Static438

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Irreducible statement cannot be decomposed!
WARN  - Method method5602 ()LClass22; couldn't be decompiled.
```
</details>

# Static442

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method5922 (LClass2_Sub21_Sub2;)V couldn't be decompiled.
```
</details>

# Static477

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method6419 (I)I couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Inconsistency found while splitting protected range
WARN  - Inconsistency found while splitting protected range
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method6422 (LClass158;)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Inconsistency found while splitting protected range
WARN  - Method method6423 (IZ)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Inconsistency found while splitting protected range
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method6424 (LClass158;)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method6426 (LClass2_Sub2_Sub10;I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Inconsistency found while splitting protected range
WARN  - Method method6428 (IZ)V couldn't be decompiled.
WARN  - Method method6429 (LClass2_Sub42;I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method6433 (Ljava/lang/String;I)V couldn't be decompiled.
WARN  - Method method6436 (LClass244;II)V couldn't be decompiled.
```
</details>

# Static485

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method6475 (LClass2_Sub21;LClass392;I)V couldn't be decompiled.
```
</details>

# Static493

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method6532 (I)LClass2_Sub2_Sub10; couldn't be decompiled.
```
</details>

# Static522

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method6830 (Z[[[BIBIIZ)V couldn't be decompiled.
```
</details>

# Static524

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method6838 ()I couldn't be decompiled.
```
</details>

# Static528

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method3448 ()I couldn't be decompiled.
```
</details>

# Static542

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7196 (LClass244;III)LClass2_Sub2_Sub10; couldn't be decompiled.
```
</details>

# Static581

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method7618 ()Z couldn't be decompiled.
```
</details>

# Static601

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method7814 (ILjava/lang/String;ZI)V couldn't be decompiled.
```
</details>

# Static62

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method1312 (LClass392;Ljava/lang/Object;B)V couldn't be decompiled.
```
</details>

# Static644

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method8401 (LClass392;IILjava/awt/Component;)LClass56; couldn't be decompiled.
```
</details>

# Static652

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method8460 (II)V couldn't be decompiled.
```
</details>

# Static655

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method8498 (Ljava/lang/String;ILjava/lang/String;)Ljava/io/File; couldn't be decompiled.
```
</details>

# Static674

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8710 ()V couldn't be decompiled.
```
</details>

# Static700

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method9035 (LClass19;Ljava/lang/String;ZLClass383;LClass14;)V couldn't be decompiled.
```
</details>

# Static715

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method9259 ()V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method9261 ()V couldn't be decompiled.
```
</details>

# Static77

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method1555 ()V couldn't be decompiled.
```
</details>

# Static81

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method1579 (Ljava/lang/String;)V couldn't be decompiled.
```
</details>

# Static86

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Method method1652 ()V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method1654 (I)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method1655 ()V couldn't be decompiled.
WARN  - Method method1660 (LClass158;)Z couldn't be decompiled.
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method1664 ()V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method1669 ([LClass158;IIIIIIIIIII)V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method1670 (I)V couldn't be decompiled.
```
</details>

# Static95

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method1833 (Ljava/lang/Class;Ljava/lang/String;)Z couldn't be decompiled.
```
</details>

<details>
    <summary>Obfuscated Bytecode</summary>

```
.method static final a : (Ljava/lang/Class;ZLjava/lang/String;)Z
    .code stack 7 locals 9
L0:     iload_1
L1:     iconst_1
L2:     if_icmpeq L14
L5:     bipush 100
L7:     invokestatic Method cu g (B)V
L10:    goto L14
L13:    athrow
L14:    getstatic Field cu P I
L17:    iconst_1
L18:    iadd
L19:    putstatic Field cu P I
L22:    getstatic Field ef g Ljava/util/Hashtable;
L25:    aload_2
L26:    invokevirtual Method java/util/Hashtable get (Ljava/lang/Object;)Ljava/lang/Object;
L29:    checkcast java/lang/Class
L32:    astore_3
L33:    aload_3
L34:    ifnull L57
        .catch java/lang/NoSuchMethodException from L37 to L54 using L54
        .catch java/lang/NoSuchMethodException from L33 to L48 using L51
L37:    aload_3
L38:    invokevirtual Method java/lang/Class getClassLoader ()Ljava/lang/ClassLoader;
L41:    aload_0
L42:    invokevirtual Method java/lang/Class getClassLoader ()Ljava/lang/ClassLoader;
L45:    if_acmpeq L55
L48:    goto L52
L51:    athrow
L52:    iconst_0
L53:    ireturn
L54:    athrow
L55:    iconst_1
L56:    ireturn
L57:    aconst_null
L58:    astore 4
L60:    aload 4
L62:    ifnonnull L77
L65:    getstatic Field er c Ljava/util/Hashtable;
L68:    aload_2
L69:    invokevirtual Method java/util/Hashtable get (Ljava/lang/Object;)Ljava/lang/Object;
L72:    checkcast java/io/File
L75:    astore 4
L77:    aload 4
L79:    ifnull L303
        .catch java/lang/NoSuchMethodException from L82 to L254 using L254
        .catch java/lang/Throwable from L82 to L254 using L299
L82:    new java/io/File
L85:    dup
L86:    aload 4
L88:    invokevirtual Method java/io/File getCanonicalPath ()Ljava/lang/String;
L91:    invokespecial Method java/io/File <init> (Ljava/lang/String;)V
L94:    astore 4
L96:    getstatic Field cu qb [Ljava/lang/String;
L99:    bipush 34
L101:   aaload
L102:   invokestatic Method java/lang/Class forName (Ljava/lang/String;)Ljava/lang/Class;
L105:   astore 5
L107:   getstatic Field cu qb [Ljava/lang/String;
L110:   bipush 32
L112:   aaload
L113:   invokestatic Method java/lang/Class forName (Ljava/lang/String;)Ljava/lang/Class;
L116:   astore 6
L118:   aload 6
L120:   getstatic Field cu qb [Ljava/lang/String;
L123:   bipush 30
L125:   aaload
L126:   iconst_1
L127:   anewarray java/lang/Class
L130:   dup
L131:   iconst_0
L132:   getstatic Field java/lang/Boolean TYPE Ljava/lang/Class;
L135:   aastore
L136:   invokevirtual Method java/lang/Class getDeclaredMethod (Ljava/lang/String;[Ljava/lang/Class;)Ljava/lang/reflect/Method;
L139:   astore 7
L141:   aload 5
L143:   getstatic Field cu qb [Ljava/lang/String;
L146:   bipush 31
L148:   aaload
L149:   iconst_2
L150:   anewarray java/lang/Class
L153:   dup
L154:   iconst_0
L155:   getstatic Field cu qb [Ljava/lang/String;
L158:   bipush 33
L160:   aaload
L161:   invokestatic Method java/lang/Class forName (Ljava/lang/String;)Ljava/lang/Class;
L164:   aastore
L165:   dup
L166:   iconst_1
L167:   getstatic Field cu qb [Ljava/lang/String;
L170:   bipush 28
L172:   aaload
L173:   invokestatic Method java/lang/Class forName (Ljava/lang/String;)Ljava/lang/Class;
L176:   aastore
L177:   invokevirtual Method java/lang/Class getDeclaredMethod (Ljava/lang/String;[Ljava/lang/Class;)Ljava/lang/reflect/Method;
L180:   astore 8
L182:   aload 7
L184:   aload 8
L186:   iconst_1
L187:   anewarray java/lang/Object
L190:   dup
L191:   iconst_0
L192:   getstatic Field java/lang/Boolean TRUE Ljava/lang/Boolean;
L195:   aastore
L196:   invokevirtual Method java/lang/reflect/Method invoke (Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
L199:   pop
L200:   aload 8
L202:   invokestatic Method java/lang/Runtime getRuntime ()Ljava/lang/Runtime;
L205:   iconst_2
L206:   anewarray java/lang/Object
L209:   dup
L210:   iconst_0
L211:   aload_0
L212:   aastore
L213:   dup
L214:   iconst_1
L215:   aload 4
L217:   invokevirtual Method java/io/File getPath ()Ljava/lang/String;
L220:   aastore
L221:   invokevirtual Method java/lang/reflect/Method invoke (Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
L224:   pop
L225:   aload 7
L227:   aload 8
L229:   iconst_1
L230:   anewarray java/lang/Object
L233:   dup
L234:   iconst_0
L235:   getstatic Field java/lang/Boolean FALSE Ljava/lang/Boolean;
L238:   aastore
L239:   invokevirtual Method java/lang/reflect/Method invoke (Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
L242:   pop
L243:   getstatic Field ef g Ljava/util/Hashtable;
L246:   aload_2
L247:   aload_0
L248:   invokevirtual Method java/util/Hashtable put (Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;
L251:   pop
L252:   iconst_1
L253:   ireturn
        .catch java/lang/NoSuchMethodException from L254 to L279 using L279
        .catch java/lang/RuntimeException from L0 to L305 using L305
L254:   pop
L255:   aload 4
L257:   invokevirtual Method java/io/File getPath ()Ljava/lang/String;
L260:   invokestatic Method java/lang/System load (Ljava/lang/String;)V
L263:   getstatic Field ef g Ljava/util/Hashtable;
L266:   aload_2
L267:   getstatic Field cu Q Ljava/lang/Class;
L270:   ifnull L280
L273:   getstatic Field cu Q Ljava/lang/Class;
L276:   goto L293
L279:   athrow
L280:   getstatic Field cu qb [Ljava/lang/String;
L283:   bipush 29
L285:   aaload
L286:   invokestatic Method cu a (Ljava/lang/String;)Ljava/lang/Class;
L289:   dup
L290:   putstatic Field cu Q Ljava/lang/Class;
L293:   invokevirtual Method java/util/Hashtable put (Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;
L296:   pop
L297:   iconst_1
L298:   ireturn
L299:   pop
L300:   goto L303
L303:   iconst_0
L304:   ireturn
L305:   astore_3
L306:   aload_3
L307:   new java/lang/StringBuffer
L310:   dup
L311:   getstatic Field cu qb [Ljava/lang/String;
L314:   bipush 27
L316:   aaload
L317:   invokespecial Method java/lang/StringBuffer <init> (Ljava/lang/String;)V
L320:   aload_0
L321:   ifnull L333
L324:   getstatic Field cu qb [Ljava/lang/String;
L327:   iconst_4
L328:   aaload
L329:   goto L338
L332:   athrow
L333:   getstatic Field cu qb [Ljava/lang/String;
L336:   iconst_2
L337:   aaload
        .catch java/lang/NoSuchMethodException from L338 to L367 using L367
        .catch java/lang/NoSuchMethodException from L306 to L332 using L332
        .catch java/lang/NoSuchMethodException from L0 to L10 using L13
L338:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L341:   bipush 44
L343:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L346:   iload_1
L347:   invokevirtual Method java/lang/StringBuffer append (Z)Ljava/lang/StringBuffer;
L350:   bipush 44
L352:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L355:   aload_2
L356:   ifnull L368
L359:   getstatic Field cu qb [Ljava/lang/String;
L362:   iconst_4
L363:   aaload
L364:   goto L373
L367:   athrow
L368:   getstatic Field cu qb [Ljava/lang/String;
L371:   iconst_2
L372:   aaload
L373:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L376:   bipush 41
L378:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L381:   invokevirtual Method java/lang/StringBuffer toString ()Ljava/lang/String;
L384:   invokestatic Method hd a (Ljava/lang/Throwable;Ljava/lang/String;)Lfl;
L387:   athrow
L388:   
    .end code
.end method
```
</details>

<details>
    <summary>2011 Deob Bytecode</summary>

```
.method static final method830 : (Ljava/lang/Class;ZLjava/lang/String;)Z
    .code stack 6 locals 9
L0:     iload_1
L1:     iconst_1
L2:     if_icmpeq L10
L5:     bipush 100
L7:     invokestatic Method Animable_Sub1_Sub1 method827 (B)V
L10:    getstatic Field Animable_Sub1_Sub1 anInt10591 I
L13:    iconst_1
L14:    iadd
L15:    putstatic Field Animable_Sub1_Sub1 anInt10591 I
L18:    getstatic Field Class71 aHashtable958 Ljava/util/Hashtable;
L21:    aload_2
L22:    invokevirtual Method java/util/Hashtable get (Ljava/lang/Object;)Ljava/lang/Object;
L25:    checkcast java/lang/Class
L28:    astore_3
L29:    aload_3
L30:    ifnull L48
L33:    aload_3
L34:    invokevirtual Method java/lang/Class getClassLoader ()Ljava/lang/ClassLoader;
L37:    aload_0
L38:    invokevirtual Method java/lang/Class getClassLoader ()Ljava/lang/ClassLoader;
L41:    if_acmpeq L46
L44:    iconst_0
L45:    ireturn
L46:    iconst_1
L47:    ireturn
L48:    aconst_null
L49:    astore 4
L51:    aload 4
L53:    ifnonnull L68
L56:    getstatic Field Class85 aHashtable1157 Ljava/util/Hashtable;
L59:    aload_2
L60:    invokevirtual Method java/util/Hashtable get (Ljava/lang/Object;)Ljava/lang/Object;
L63:    checkcast java/io/File
L66:    astore 4
L68:    aload 4
L70:    ifnull L264
        .catch java/lang/NoSuchMethodException from L73 to L220 using L221
        .catch java/lang/Throwable from L73 to L220 using L262
L73:    new java/io/File
L76:    dup
L77:    aload 4
L79:    invokevirtual Method java/io/File getCanonicalPath ()Ljava/lang/String;
L82:    invokespecial Method java/io/File <init> (Ljava/lang/String;)V
L85:    astore 4
L87:    ldc "java.lang.Runtime"
L89:    invokestatic Method java/lang/Class forName (Ljava/lang/String;)Ljava/lang/Class;
L92:    astore 5
L94:    ldc "java.lang.reflect.AccessibleObject"
L96:    invokestatic Method java/lang/Class forName (Ljava/lang/String;)Ljava/lang/Class;
L99:    astore 6
L101:   aload 6
L103:   ldc "setAccessible"
L105:   iconst_1
L106:   anewarray java/lang/Class
L109:   dup
L110:   iconst_0
L111:   getstatic Field java/lang/Boolean TYPE Ljava/lang/Class;
L114:   aastore
L115:   invokevirtual Method java/lang/Class getDeclaredMethod (Ljava/lang/String;[Ljava/lang/Class;)Ljava/lang/reflect/Method;
L118:   astore 7
L120:   aload 5
L122:   ldc "load0"
L124:   iconst_2
L125:   anewarray java/lang/Class
L128:   dup
L129:   iconst_0
L130:   ldc "java.lang.Class"
L132:   invokestatic Method java/lang/Class forName (Ljava/lang/String;)Ljava/lang/Class;
L135:   aastore
L136:   dup
L137:   iconst_1
L138:   ldc "java.lang.String"
L140:   invokestatic Method java/lang/Class forName (Ljava/lang/String;)Ljava/lang/Class;
L143:   aastore
L144:   invokevirtual Method java/lang/Class getDeclaredMethod (Ljava/lang/String;[Ljava/lang/Class;)Ljava/lang/reflect/Method;
L147:   astore 8
L149:   aload 7
L151:   aload 8
L153:   iconst_1
L154:   anewarray java/lang/Object
L157:   dup
L158:   iconst_0
L159:   getstatic Field java/lang/Boolean TRUE Ljava/lang/Boolean;
L162:   aastore
L163:   invokevirtual Method java/lang/reflect/Method invoke (Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
L166:   pop
L167:   aload 8
L169:   invokestatic Method java/lang/Runtime getRuntime ()Ljava/lang/Runtime;
L172:   iconst_2
L173:   anewarray java/lang/Object
L176:   dup
L177:   iconst_0
L178:   aload_0
L179:   aastore
L180:   dup
L181:   iconst_1
L182:   aload 4
L184:   invokevirtual Method java/io/File getPath ()Ljava/lang/String;
L187:   aastore
L188:   invokevirtual Method java/lang/reflect/Method invoke (Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
L191:   pop
L192:   aload 7
L194:   aload 8
L196:   iconst_1
L197:   anewarray java/lang/Object
L200:   dup
L201:   iconst_0
L202:   getstatic Field java/lang/Boolean FALSE Ljava/lang/Boolean;
L205:   aastore
L206:   invokevirtual Method java/lang/reflect/Method invoke (Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
L209:   pop
L210:   getstatic Field Class71 aHashtable958 Ljava/util/Hashtable;
L213:   aload_2
L214:   aload_0
L215:   invokevirtual Method java/util/Hashtable put (Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;
L218:   pop
L219:   iconst_1
L220:   ireturn
L221:   astore 5
L223:   aload 4
L225:   invokevirtual Method java/io/File getPath ()Ljava/lang/String;
L228:   invokestatic Method java/lang/System load (Ljava/lang/String;)V
L231:   getstatic Field Class71 aHashtable958 Ljava/util/Hashtable;
L234:   aload_2
L235:   getstatic Field Animable_Sub1_Sub1 aClass10619 Ljava/lang/Class;
L238:   ifnonnull L253
L241:   ldc "Class304"
L243:   invokestatic Method Animable_Sub1_Sub1 method832 (Ljava/lang/String;)Ljava/lang/Class;
L246:   dup
L247:   putstatic Field Animable_Sub1_Sub1 aClass10619 Ljava/lang/Class;
L250:   goto L256
L253:   getstatic Field Animable_Sub1_Sub1 aClass10619 Ljava/lang/Class;
L256:   invokevirtual Method java/util/Hashtable put (Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;
L259:   pop
L260:   iconst_1
L261:   ireturn
L262:   astore 5
L264:   iconst_0
L265:   ireturn
L266:   
        .linenumbertable
            L0 325
            L5 326
            L10 328
            L18 329
            L29 330
            L33 331
            L44 332
            L46 334
            L48 336
            L51 337
            L56 338
            L68 340
            L73 342
            L87 343
            L94 344
            L101 345
            L120 346
            L149 347
            L167 348
            L192 349
            L210 350
            L219 351
            L221 352
            L223 353
            L231 354
            L260 355
            L262 356
            L264 360
        .end linenumbertable
    .end code
.end method
```
</details>

<details>
    <summary>OpenRS2 Deob Bytecode</summary>

```
.method public static method1833 : (Ljava/lang/Class;Ljava/lang/String;)Z
    .code stack 6 locals 8
L0:     goto L4
L3:     athrow
L4:     getstatic Field Static139 aHashtable2 Ljava/util/Hashtable;
L7:     aload_1
L8:     invokevirtual Method java/util/Hashtable get (Ljava/lang/Object;)Ljava/lang/Object;
L11:    checkcast java/lang/Class
L14:    astore_2
L15:    aload_2
L16:    ifnull L39
        .catch java/lang/NoSuchMethodException from L19 to L36 using L36
        .catch java/lang/NoSuchMethodException from L15 to L30 using L33
L19:    aload_2
L20:    invokevirtual Method java/lang/Class getClassLoader ()Ljava/lang/ClassLoader;
L23:    aload_0
L24:    invokevirtual Method java/lang/Class getClassLoader ()Ljava/lang/ClassLoader;
L27:    if_acmpeq L37
L30:    goto L34
L33:    athrow
L34:    iconst_0
L35:    ireturn
L36:    athrow
L37:    iconst_1
L38:    ireturn
L39:    aconst_null
L40:    astore_3
L41:    aload_3
L42:    ifnonnull L56
L45:    getstatic Field Static156 aHashtable3 Ljava/util/Hashtable;
L48:    aload_1
L49:    invokevirtual Method java/util/Hashtable get (Ljava/lang/Object;)Ljava/lang/Object;
L52:    checkcast java/io/File
L55:    astore_3
L56:    aload_3
L57:    ifnull L246
        .catch java/lang/NoSuchMethodException from L60 to L205 using L205
        .catch java/lang/Throwable from L60 to L205 using L245
L60:    new java/io/File
L63:    dup
L64:    aload_3
L65:    invokevirtual Method java/io/File getCanonicalPath ()Ljava/lang/String;
L68:    invokespecial Method java/io/File <init> (Ljava/lang/String;)V
L71:    astore_3
L72:    ldc "java.lang.Runtime"
L74:    invokestatic Method java/lang/Class forName (Ljava/lang/String;)Ljava/lang/Class;
L77:    astore 4
L79:    ldc "java.lang.reflect.AccessibleObject"
L81:    invokestatic Method java/lang/Class forName (Ljava/lang/String;)Ljava/lang/Class;
L84:    astore 5
L86:    aload 5
L88:    ldc "setAccessible"
L90:    iconst_1
L91:    anewarray java/lang/Class
L94:    dup
L95:    iconst_0
L96:    getstatic Field java/lang/Boolean TYPE Ljava/lang/Class;
L99:    aastore
L100:   invokevirtual Method java/lang/Class getDeclaredMethod (Ljava/lang/String;[Ljava/lang/Class;)Ljava/lang/reflect/Method;
L103:   astore 6
L105:   aload 4
L107:   ldc "load0"
L109:   iconst_2
L110:   anewarray java/lang/Class
L113:   dup
L114:   iconst_0
L115:   ldc "java.lang.Class"
L117:   invokestatic Method java/lang/Class forName (Ljava/lang/String;)Ljava/lang/Class;
L120:   aastore
L121:   dup
L122:   iconst_1
L123:   ldc "java.lang.String"
L125:   invokestatic Method java/lang/Class forName (Ljava/lang/String;)Ljava/lang/Class;
L128:   aastore
L129:   invokevirtual Method java/lang/Class getDeclaredMethod (Ljava/lang/String;[Ljava/lang/Class;)Ljava/lang/reflect/Method;
L132:   astore 7
L134:   aload 6
L136:   aload 7
L138:   iconst_1
L139:   anewarray java/lang/Object
L142:   dup
L143:   iconst_0
L144:   getstatic Field java/lang/Boolean TRUE Ljava/lang/Boolean;
L147:   aastore
L148:   invokevirtual Method java/lang/reflect/Method invoke (Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
L151:   pop
L152:   aload 7
L154:   invokestatic Method java/lang/Runtime getRuntime ()Ljava/lang/Runtime;
L157:   iconst_2
L158:   anewarray java/lang/Object
L161:   dup
L162:   iconst_0
L163:   aload_0
L164:   aastore
L165:   dup
L166:   iconst_1
L167:   aload_3
L168:   invokevirtual Method java/io/File getPath ()Ljava/lang/String;
L171:   aastore
L172:   invokevirtual Method java/lang/reflect/Method invoke (Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
L175:   pop
L176:   aload 6
L178:   aload 7
L180:   iconst_1
L181:   anewarray java/lang/Object
L184:   dup
L185:   iconst_0
L186:   getstatic Field java/lang/Boolean FALSE Ljava/lang/Boolean;
L189:   aastore
L190:   invokevirtual Method java/lang/reflect/Method invoke (Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
L193:   pop
L194:   getstatic Field Static139 aHashtable2 Ljava/util/Hashtable;
L197:   aload_1
L198:   aload_0
L199:   invokevirtual Method java/util/Hashtable put (Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;
L202:   pop
L203:   iconst_1
L204:   ireturn
        .catch java/lang/NoSuchMethodException from L205 to L229 using L229
        .catch java/lang/RuntimeException from L0 to L248 using L248
L205:   pop
L206:   aload_3
L207:   invokevirtual Method java/io/File getPath ()Ljava/lang/String;
L210:   invokestatic Method java/lang/System load (Ljava/lang/String;)V
L213:   getstatic Field Static139 aHashtable2 Ljava/util/Hashtable;
L216:   aload_1
L217:   getstatic Field Static95 aClass6 Ljava/lang/Class;
L220:   ifnull L230
L223:   getstatic Field Static95 aClass6 Ljava/lang/Class;
L226:   goto L239
L229:   athrow
L230:   ldc "sca"
L232:   invokestatic Method Class8_Sub2_Sub2_Sub1 a (Ljava/lang/String;)Ljava/lang/Class;
L235:   dup
L236:   putstatic Field Static95 aClass6 Ljava/lang/Class;
L239:   invokevirtual Method java/util/Hashtable put (Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;
L242:   pop
L243:   iconst_1
L244:   ireturn
L245:   pop
L246:   iconst_0
L247:   ireturn
L248:   astore_2
L249:   aload_2
L250:   new java/lang/StringBuffer
L253:   dup
L254:   ldc "cu.IA("
L256:   invokespecial Method java/lang/StringBuffer <init> (Ljava/lang/String;)V
L259:   aload_0
L260:   ifnull L269
L263:   ldc "{...}"
L265:   goto L271
L268:   athrow
L269:   ldc "null"
        .catch java/lang/NoSuchMethodException from L271 to L297 using L297
        .catch java/lang/NoSuchMethodException from L249 to L268 using L268
        .catch java/lang/NoSuchMethodException from L0 to L3 using L3
L271:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L274:   bipush 44
L276:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L279:   iconst_1
L280:   invokevirtual Method java/lang/StringBuffer append (Z)Ljava/lang/StringBuffer;
L283:   bipush 44
L285:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L288:   aload_1
L289:   ifnull L298
L292:   ldc "{...}"
L294:   goto L300
L297:   athrow
L298:   ldc "null"
L300:   invokevirtual Method java/lang/StringBuffer append (Ljava/lang/String;)Ljava/lang/StringBuffer;
L303:   bipush 41
L305:   invokevirtual Method java/lang/StringBuffer append (C)Ljava/lang/StringBuffer;
L308:   invokevirtual Method java/lang/StringBuffer toString ()Ljava/lang/String;
L311:   invokestatic Method Static233 method3380 (Ljava/lang/Throwable;Ljava/lang/String;)LRuntimeException_Sub1;
L314:   athrow
L315:   
        .attribute OriginalPcTable b'\x00\x97\x00\x03\x00\x06\x00\x04\x00\x0B\x00\x07\x00\x0C\x00\x08\x00\x0D\x00\x0B\x00\x0E\x00\x0E\x00\x0F\x00\x0F\x00\x10\x00\x10\x00\x11\x00\x13\x00\x12\x00\x14\x00\x13\x00\x17\x00\x14\x00\x18\x00\x15\x00\x1B\x00\x16\x00\x1E\x00\x17\x00\x21\x00\x18\x00\x22\x00\x19\x00\x23\x00\x1A\x00\x24\x00\x1B\x00\x25\x00\x1C\x00\x26\x00\x1D\x00\x27\x00\x1E\x00\x28\x00\x1F\x00\x29\x00\x20\x00\x2A\x00\x21\x00\x2D\x00\x22\x00\x30\x00\x23\x00\x31\x00\x24\x00\x34\x00\x25\x00\x37\x00\x26\x00\x38\x00\x27\x00\x39\x00\x28\x00\x3C\x00\x29\x00\x3F\x00\x2A\x00\x40\x00\x2B\x00\x41\x00\x2C\x00\x44\x00\x2D\x00\x47\x00\x2E\x00\x4A\x00\x32\x00\x4D\x00\x33\x00\x51\x00\x37\x00\x54\x00\x38\x00\x56\x00\x39\x00\x5A\x00\x3D\x00\x5B\x00\x3E\x00\x5E\x00\x3F\x00\x5F\x00\x40\x00\x60\x00\x41\x00\x63\x00\x42\x00\x64\x00\x43\x00\x67\x00\x44\x00\x69\x00\x45\x00\x6D\x00\x49\x00\x6E\x00\x4A\x00\x71\x00\x4B\x00\x72\x00\x4C\x00\x75\x00\x50\x00\x78\x00\x51\x00\x79\x00\x52\x00\x7A\x00\x53\x00\x7D\x00\x57\x00\x80\x00\x58\x00\x81\x00\x59\x00\x84\x00\x5A\x00\x86\x00\x5B\x00\x88\x00\x5C\x00\x8A\x00\x5D\x00\x8B\x00\x5E\x00\x8E\x00\x5F\x00\x8F\x00\x60\x00\x90\x00\x61\x00\x93\x00\x62\x00\x94\x00\x63\x00\x97\x00\x64\x00\x98\x00\x65\x00\x9A\x00\x66\x00\x9D\x00\x67\x00\x9E\x00\x68\x00\xA1\x00\x69\x00\xA2\x00\x6A\x00\xA3\x00\x6B\x00\xA4\x00\x6C\x00\xA5\x00\x6D\x00\xA6\x00\x6E\x00\xA7\x00\x6F\x00\xA8\x00\x70\x00\xAB\x00\x71\x00\xAC\x00\x72\x00\xAF\x00\x73\x00\xB0\x00\x74\x00\xB2\x00\x75\x00\xB4\x00\x76\x00\xB5\x00\x77\x00\xB8\x00\x78\x00\xB9\x00\x79\x00\xBA\x00\x7A\x00\xBD\x00\x7B\x00\xBE\x00\x7C\x00\xC1\x00\x7D\x00\xC2\x00\x7E\x00\xC5\x00\x7F\x00\xC6\x00\x80\x00\xC7\x00\x81\x00\xCA\x00\x82\x00\xCB\x00\x83\x00\xCC\x00\x84\x00\xCD\x00\x85\x00\xCE\x00\x86\x00\xCF\x00\x87\x00\xD2\x00\x88\x00\xD5\x00\x89\x00\xD8\x00\x8A\x00\xD9\x00\x8B\x00\xDC\x00\x8C\x00\xDF\x00\x8D\x00\xE2\x00\x8E\x00\xE5\x00\x8F\x00\xE8\x00\x93\x00\xEB\x00\x94\x00\xEC\x00\x95\x00\xEF\x00\x96\x00\xF2\x00\x97\x00\xF3\x00\x98\x00\xF4\x00\x99\x00\xF5\x00\x9A\x00\xF6\x00\x9C\x00\xF7\x00\x9D\x00\xF8\x00\x9E\x00\xF9\x00\x9F\x00\xFA\x00\xA0\x00\xFD\x00\xA1\x01\x00\x00\xA5\x01\x03\x00\xA6\x01\x04\x00\xA7\x01\x09\x00\xAB\x01\x0C\x00\xAC\x01\x0F\x00\xB0\x01\x12\x00\xB1\x01\x14\x00\xB2\x01\x18\x00\xB4\x01\x1B\x00\xB5\x01\x1D\x00\xB6\x01\x20\x00\xB7\x01\x21\x00\xB8\x01\x26\x00\xBC\x01\x29\x00\xBD\x01\x2C\x00\xC1\x01\x2F\x00\xC2\x01\x31\x00\xC3\x01\x34\x00\xC4\x01\x37\x00\xC5\x01\x3A\x00\xC6\x00\x00'
    .end code
    .runtime invisible annotations
        .annotation Lorg/openrs2/deob/annotation/OriginalMember;
            owner = string "client!cu"
            name = string a
            descriptor = string (Ljava/lang/Class;ZLjava/lang/String;)Z
        .end annotation
    .end runtime
    .runtime invisible paramannotations
        .paramannotation
            .annotation Lorg/openrs2/deob/annotation/OriginalArg;
                value = int 0
            .end annotation
        .end paramannotation
        .paramannotation
            .annotation Lorg/openrs2/deob/annotation/OriginalArg;
                value = int 2
            .end annotation
        .end paramannotation
    .end runtime
    .methodparameters
        [0]
        [0]
    .end methodparameters
.end method
```
</details>

# client

<details>
    <summary>Fernflower Log</summary>

```
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method main ([Ljava/lang/String;)V couldn't be decompiled.
WARN  - Method method1641 ()V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method1656 ()V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method1658 ()V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method1666 ()V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method1647 ()V couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method init ()V couldn't be decompiled.
```
</details>

# oa

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method7942 (Ljava/awt/Canvas;II)V couldn't be decompiled.
WARN  - Method method8017 (LClass383;[LClass409;Z)LClass14; couldn't be decompiled.
WARN  - Heavily obfuscated exception ranges found!
WARN  - Method method8029 (Ljava/awt/Canvas;II)V couldn't be decompiled.
WARN  - Method method7994 ()V couldn't be decompiled.
```
</details>

# p

<details>
    <summary>Fernflower Log</summary>

```
ERROR - Statement cannot be decomposed although reducible!
WARN  - Method method6448 ([Ljava/awt/Rectangle;III)V couldn't be decompiled.
```
</details>

<details>
    <summary>Obfuscated Bytecode</summary>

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
</details>

<details>
    <summary>2011 Deob Bytecode</summary>

```
.method final method2770 : ([Ljava/awt/Rectangle;III)V
    .code stack 7 locals 9
L0:     aload_0
L1:     getfield Field p aCanvas5018 Ljava/awt/Canvas;
L4:     invokevirtual Method java/awt/Canvas getTreeLock ()Ljava/lang/Object;
L7:     dup
L8:     astore 5
L10:    monitorenter
        .catch [0] from L11 to L82 using L85
L11:    iconst_0
L12:    istore 6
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
L66:    invokespecial Method p K (IIIIII)V
L69:    iinc 6 1
L72:    goto L14
L75:    iconst_0
L76:    putstatic Field p aBoolean5017 Z
L79:    aload 5
L81:    monitorexit
L82:    goto L93
        .catch [0] from L85 to L90 using L85
        .catch java/lang/Exception from L0 to L93 using L96
L85:    astore 8
L87:    aload 5
L89:    monitorexit
L90:    aload 8
L92:    athrow
L93:    goto L104
L96:    astore 5
L98:    aload_0
L99:    aload 5
L101:   invokespecial Method p method2769 (Ljava/lang/Exception;)V
L104:   return
L105:   
        .linenumbertable
            L0 51
            L11 52
            L20 53
            L26 54
            L42 55
            L69 52
            L75 58
            L79 59
            L93 62
            L96 60
            L98 61
            L104 63
        .end linenumbertable
    .end code
.end method
```
</details>

<details>
    <summary>OpenRS2 Deob Bytecode</summary>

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
L104:   
        .attribute OriginalPcTable b'\x00\x33\x00\x00\x00\x00\x00\x01\x00\x01\x00\x04\x00\x02\x00\x08\x00\x03\x00\x0A\x00\x05\x00\x0B\x00\x06\x00\x0C\x00\x07\x00\x0E\x00\x08\x00\x11\x00\x09\x00\x12\x00\x0A\x00\x14\x00\x0B\x00\x15\x00\x0C\x00\x17\x00\x0D\x00\x19\x00\x0E\x00\x1C\x00\x0F\x00\x1F\x00\x10\x00\x21\x00\x11\x00\x24\x00\x12\x00\x27\x00\x13\x00\x2A\x00\x14\x00\x2B\x00\x15\x00\x2C\x00\x16\x00\x2E\x00\x17\x00\x31\x00\x18\x00\x33\x00\x19\x00\x36\x00\x1A\x00\x38\x00\x1B\x00\x3B\x00\x1C\x00\x3D\x00\x1D\x00\x40\x00\x1E\x00\x41\x00\x1F\x00\x43\x00\x20\x00\x46\x00\x21\x00\x49\x00\x22\x00\x4A\x00\x23\x00\x4D\x00\x24\x00\x4F\x00\x25\x00\x50\x00\x26\x00\x53\x00\x27\x00\x54\x00\x28\x00\x57\x00\x29\x00\x59\x00\x2A\x00\x5A\x00\x2B\x00\x5B\x00\x2C\x00\x5D\x00\x2D\x00\x5E\x00\x2E\x00\x5F\x00\x2F\x00\x61\x00\x30\x00\x62\x00\x31\x00\x64\x00\x32\x00\x67\x00\x33\x00\x00'
    .end code
    .runtime invisible annotations
        .annotation Lorg/openrs2/deob/annotation/OriginalMember;
            owner = string "client!p"
            name = string a
            descriptor = string ([Ljava/awt/Rectangle;III)V
        .end annotation
    .end runtime
    .runtime invisible paramannotations
        .paramannotation
            .annotation Lorg/openrs2/deob/annotation/OriginalArg;
                value = int 0
            .end annotation
        .end paramannotation
        .paramannotation
            .annotation Lorg/openrs2/deob/annotation/OriginalArg;
                value = int 1
            .end annotation
        .end paramannotation
        .paramannotation
            .annotation Lorg/openrs2/deob/annotation/OriginalArg;
                value = int 2
            .end annotation
        .end paramannotation
        .paramannotation
            .annotation Lorg/openrs2/deob/annotation/OriginalArg;
                value = int 3
            .end annotation
        .end paramannotation
    .end runtime
    .methodparameters
        [0]
        [0]
        [0]
        [0]
    .end methodparameters
.end method
```
</details>

# Template

<details>
    <summary>Fernflower Log</summary>

```
```
</details>

<details>
    <summary>Obfuscated Bytecode</summary>

```
```
</details>

<details>
    <summary>2011 Deob Bytecode</summary>

```
```
</details>

<details>
    <summary>OpenRS2 Deob Bytecode</summary>

```
```
</details>
