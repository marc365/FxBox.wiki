    HERMITE:
    On _BYPS Gosub ¯PEEK4,¯DEEK4,¯TEEK4
    On _BYPS Gosub ¯SIGN4B,¯SIGN4D,¯SIGN4T
    A0#=0.5*(CNR-CNL)
    A1#=CNL-2.5*CN+2*CNR-0.5*CN2
    A2#=1.5*(CN-CNR)+0.5*(CN2-CNL)
    If N#<1
       CN=Int(((A2#*N#+A1#)*N#+A0#)*N#+CN)
    Else 
       CN=Int(A2#+A1#+A0#+CN)
    End If 
    On _BYPS Gosub ¯UNSIGNB,¯UNSIGND,¯UNSIGNT
    Return 


-


    CUBIC:
    On _BYPS Gosub ¯PEEK4,¯DEEK4,¯TEEK4
    On _BYPS Gosub ¯SIGN4B,¯SIGN4D,¯SIGN4T
    A0=(3*(CN-CNR)-CNL+CN2)/2
    A1=2*CNR+CNL-(5*CN+CN2)/2
    A2=(CNR-CNL)/2
    If N#<1
       CN=Int((((A0*N#)+A1)*N#+A2)*N#+CN)
    Else 
       CN=A0+A1+A2+CN
    End If 
    On _BYPS Gosub ¯UNSIGNB,¯UNSIGND,¯UNSIGNT
    Return 


-


    _MIX: Rem _SEL=1 
    Gosub _MIXSET
    FX_START2=Start(CBANK)+(FX_LENGTH2*PASS)
    If _PPMIX
       FX2=FX_LENGTH2
    Else 
       FX2=0 : CN3=1
    End If 
    Repeat 
       CN=Peek(FX)
       CN2=Peek(FX_START2+FX2)
       If CN>127 : Rem SIGN _MIX CHECKCLIP  
          Add CN,-256
          If CN2>127
             Add CN2,-256
             CN=Min(127,(CN+CN2)-((CN*CN2)/-128))
          Else 
             Add CN,CN2
          End If 
       Else 
          If CN2<128
             CN=Max(-128,(CN+CN2)-((CN*CN2)/127))
          Else 
             Add CN,CN2-256
          End If 
       End If 
       If CN<0 : Rem UNSIGN   
          Poke FX,CN+256
       Else 
          Poke FX,CN
       End If 
       Inc NF
       If _PPMIX and _LPMIX
          If FX2=FX_LENGTH2
             CN3=-1
          Else If FX2=0
             CN3=1
          End If 
       Else 
          If FX2=FX_LENGTH2
             If _LPMIX
                FX2=0
             Else 
                FX=FXE
             End If 
          End If 
       End If 
       Add FX2,CN3
       Inc FX
    Until FX>FXE
    _PPMIX=False
    Return


-


    _DEINTERLEAVE32BIT:
    Gosub SETPBANK
    If FX_LENGTH<2 Then Goto FLSHSCR
    FX_LENGTH2=FX_LENGTH/2
    Gosub _WORKSET
    Gosub _UNDOSET
    FX_START2=Start(WBANK)
    FX2=0
    Add FXE,-4
    Repeat 
       Loke FX_START+FX2,Leek(FX)
       Add FX,4
       Loke FX_START2+FX2,Leek(FX)
       Add FX,4
       Add FX2,4
    Until FX>FXE
    Copy FX_START2,FX_START2+FX_LENGTH2 To FX_START+FX_LENGTH2
    Goto _CLEARWORK


-


    _32BITFLIP:
    Gosub MATH
    Gosub SETPBANK
    If FX_LENGTH<2 Then Goto FLSHSCR
    Gosub _UNDOSET
    CN=0
    FX2=Start(WBANK)
    Repeat 
       CN3=Varptr(CN)
       Gosub P32FLIP
       Loke FX2,Leek(CN3) : Add FX2,4
    Until FX>FXE
    Return 



-


    _SQRTONE:
    Gosub T0NESET
    If Errtrap Then Goto NOMEMORY
    SAWN=0
    SAWMUL#=1.0
    SYNTH:
    Repeat 
       Gosub SETPBANK
       If FX_LENGTH<2 Then Goto FLSHSCR
       N#=(_2PI#*(T0NEV#*SAWMUL#))/FREQ
       Repeat 
          If SAWN>0
             CN2=Peek(FX)
          Else 
             CN2=0
          End If 
          Gosub _SIN
          If SAWN>0
             Poke FX,CN2+Int(CN/SAWMUL#)
          Else 
             Poke FX,CN
          End If 
          Inc FX
       Until FX>FXE
       SAWMUL#=SAWMUL#+2
       Inc SAWN
    Until SAWN>8
    Return 

    _SAWTONE:
    Gosub T0NESET
    If Errtrap Then Goto NOMEMORY
    SAWN=0
    SAWMUL#=0.0
    Goto SYNTH


-


    _MODULATED:
    Gosub SETREALTIME
    If FXSHOW
       If PASS=0
          Gosub SETPBANK
          If FX_LENGTH<2
             Goto FLSHSCR
          End If 
          N=0
          CHAIN$(1)="_MODULATEDP"
          Gosub _OPENFXWIN
          FXN=MDN : FXSN=MDN : FXS$=_PERCENT$ : Gosub FXDRW
          FXRUN$="MDDRW"
          Gosub _RUNFXWIN
       End If 
       If Not REQ
          Return 
       End If 
    End If 
    _MODULATEDP:
    Gosub SETPBANK
    If FX_LENGTH<2 Then Goto FLSHSCR
    Repeat 
    CN2#=1.0 : CN#=0
    Inc N
    Repeat 
       CN#=CN#+Sin(CN2#*(N#*(N)))/CN2#
       CN2#=CN2#+MDV#
       CN#=CN#*_PI2#
    If MDV#>1 Then CN2=8 Else CN2=2
    Until CN2#>CN2
    Gosub T
       Poke FX,CN
       Inc FX
    Until FX>FXE
    Return 

    MDDRW:
    MDN=FXN
    MDV#=MDN/32.0
    If MDV#=0 Then MDV#=0.01
    Locate 0,0 : Print MDV#
    FXSN=MDN
    Return


-


    _TRITONE:
    Gosub T0NESET
    If Errtrap Then Goto NOMEMORY
    Gosub SETPBANK
    If FX_LENGTH<2 Then Goto FLSHSCR
    N#= Fn T0NE#
    CN#=127
    CN2#=(N#*T0NEA)/2
    Repeat 
       CN3#=T0NEA*Cos(N#*(FX-FX_START))
       If CN3#>0
          CN#=CN#+CN2#
       Else If CN3#<0
          CN#=CN#-CN2#
       Else 
          CN#=127
       End If 
       Poke FX,Int(CN#-127)
       Inc FX
    Until FX>FXE
    Return 


-


    macros/triangular.asc
    _SAWTONE
    _COPY
    _SQRTONE
    _MODULATE
    _RANGENONE


-


    macros/sawtooth.asc
    _COSTONE
    _COPY
    _PLS50TONE
    _MODULATE
    _RANGENONE


-


    _LOGICALSHIFTLEFT:
    Gosub SETPBANK
    If FX_LENGTH<2 Then Goto FLSHSCR
    Gosub _UNDOSET
    Repeat 
       CN=Peek(FX) 
       Ror.b 1,CN
       Bclr 0,CN 
       Bset 7,CN 
       Poke FX,CN
       Inc FX
    Until FX>FXE
    Return


-


    _ECHO:
    If Not REALTIME
       If PASS=0
          WTXT$="Echo"
          Gosub ECHO_WIN
          _ECHON=_EFFN
          If _ECHON<1 or Fn KEY_ESC
             Gosub FLSHSCR
             K$=_$
             C=0
             Return 
          End If 
       End If 
    Else 
       _ECHON=200
    End If
    Gosub SETPBANK
    If FX_LENGTH<2 Then Goto FLSHSCR
    FX=FX+_ECHON
    Repeat 
       CN=Peek(FX)
       CN2=Peek(FX-_ECHON)
       Gosub SIGN2
       CN=(CN+CN2)/1.8
       Gosub UNSIGN
       Poke FX,CN
       Inc FX
    Until FX>FXE
    Return

    ECHO_WIN:
    WX=98 : WY=26 : WX2=536 : WY2=122 : _COL=_WHITE : Gosub WIN
    Ink _PANE,_WHITE
    Paper _WHITE
    Pen _GRAY
    Locate ,6 : Centre " 2nd:"+Str$(Length(PBANK)/2)+" 3rd:"+Str$(Length(PBANK)/3)+" 4th:"+Str$(Length(PBANK)/4)+" 5th:"+Str$(Length(PBANK)/5)
    Locate ,7 : Centre " 6th:"+Str$(Length(PBANK)/6)+" 7th:"+Str$(Length(PBANK)/7)+" 8th:"+Str$(Length(PBANK)/7)+" 9th:"+Str$(Length(PBANK)/9)
    Locate ,8 : Centre " 12th:"+Str$(Length(PBANK)/12)+" 16th:"+Str$(Length(PBANK)/16)+" 24th:"+Str$(Length(PBANK)/24)+" 32nd:"+Str$(Length(PBANK)/32)
    Locate ,9 : Centre " 48th:"+Str$(Length(PBANK)/48)+" 64th:"+Str$(Length(PBANK)/64)+" 96th:"+Str$(Length(PBANK)/96)+" 128th:"+Str$(Length(PBANK)/128)
    _EFFN=0
    T$=_$
    Repeat 
       If Fn KEY_PRESS and C<11
          T$=T$+K$
          Inc _EFFN
       End If 
       If C=65 and _EFFN>0
          Dec _EFFN
          T$=Mid$(T$,0,_COUNT)
       End If 
       Ink _BG,_WHITE
       Text 226,89,"bytes:"+T$+_SCORE$+_SPACE$
       Gosub GVAL
    Until Fn KEY_RETURN or Fn KEY_ESC
    _EFFN=Val(T$)
    Return


-


    MEDTOTRACKER:
    NN=0
    _CHANNEL=0
    For N=0 To Len(S$)-1 Step 4
       Inc _CHANNEL
       CN=Varptr(S$) : Add CN,N
       'xnnnnnnn xxiiiiii cccccccc dddddddd 
       _NOTE=Peek(CN) : Inc CN : Rem 0 - $7F
       _INST=Peek(CN) : Inc CN : Rem 0 - $3F
       _CMND=Peek(CN) : Inc CN : Rem 0 - $FF
       _DATA=Peek(CN) : Rem 0 - $FF
       If _NOTE>0
          CN=_NOTE/12
          CN2=_NOTE-(CN*12)
          If CN2=0
             Dec _NOTE : Dec CN
          End If 
          LINE$=LINE$+CHROM$(CN2) 
          LINE$=LINE$+Str$(CN+1)-_SPACE$ : Rem octave
       Else 
          LINE$=LINE$+"---"
       End If 
       If _INST<32 
          LINE$=LINE$+_SPACE$
       Else  
          LINE$=LINE$+"1"
          Add _INST,-32
       End If  
       If _INST<10 
          LINE$=LINE$+(Str$(_INST)-_SPACE$)
       Else  
          LINE$=LINE$+(Chr$(_INST-10+65)-_SPACE$)
       End If  
       If _CMND<16 
          LINE$=LINE$+"0"
       End If  
       LINE$=LINE$+(Hex$(_CMND)-"$") 
       If _DATA<16 
          LINE$=LINE$+"0"
       End If  
       LINE$=LINE$+(Hex$(_DATA)-"$") 
       Inc NN
       If NN=TRACKS
          Print Left$(LINE$,72) : Rem 8 channels  
          _CHANNEL=0
          LINE$=_$
          NN=0
       End If 
    Next N
    Return


-


    ¯CHAIN:
    _CHAIN=Val(T$)
    Return

    ¯SETFX:
    Gosub CHECKFX
    If MENFX or T$=_$
       CHAIN$(_CHAIN)=T$
    Else 
       Goto ¯CANTFIND
    End If 
    Return 

    _TGLREALTIME:
    If REALTIME
       REALTIME=False
    Else 
       REALTIME=True
    End If 
    Return 

    DTA:
    Data "CHAIN=","¯CHAIN"
    Data "SETFX","¯SETFX"

-


    MIXFROMMARK:
    If RL<2
       FX_START=Start(PBANK)+RST
       FX_LENGTH=(P_LENGTH*(PASS+1))-RST
       FX=FX_START
       FXE=FX_START+FX_LENGTH-1
    End If 
    Return 

-    

    _POLYDRAW:
    RENDERING=True
    XWAVE=0 : YWAVE=HDR_H+(WVE_H/2) : SYWAVE=64 : SXWAVE=640 
    D_LENGTH=Length(5)-ST-FIN
    Cls 1,XWAVE,YWAVE-SYWAVE To XWAVE+SXWAVE+1,YWAVE+SYWAVE
    Gosub DRWINFO
    If Length(5)=0
       Polyline XWAVE,YWAVE To SXWAVE,YWAVE
       Return 
    End If 
    Ink 2
    If D_LENGTH
       AD=Start(5)+ST
       S=(D_LENGTH*64)/SXWAVE
       Plot XWAVE,YWAVE
       DA=0
       Repeat 
          CN=Peek(AD+DA/256)
          DX=XWAVE+((DA/256)*SXWAVE)/D_LENGTH
          If CN<128
             Polyline To DX,YWAVE+(CN*SYWAVE)/96
          Else 
             Polyline To DX,YWAVE+((CN-256)*SYWAVE)/96
          End If 
          DA=DA+S
       Until DA/256>D_LENGTH
    End If 
    RENDERING=False
    Goto _COPYWAVE

-

    _DISTORT:
    Gosub SETREALTIME
    If _SHOW
       Inc PASS
       If PASS<2
          Gosub SET_PBANK
          If FX_LENGTH<2
             Goto FLSHSCR
          End If 
          CHAIN$(1)="_DISTORTP"
          Gosub _OPENFXWIN
          FXN=DISN : FXSN=DISN : FXS$="%" : Gosub FXDRW
          FXRUN$="DISDRW"
          Gosub _RUNFXWIN
       End If 
       If Not REQ
          Return 
       End If 
    End If
    _DISTORTP:
    Gosub SET_PBANK
    If FX_LENGTH<2 Then Goto FLSHSCR
    HMAX#=127.0
    Repeat 
       CN=Peek(FX)
       Gosub SIGN
       CN=Int(HMAX#*Atan(DISV#*(CN/HMAX#)))
       Gosub UNSIGN
       Poke FX,CN
       Inc FX
    Until FX>FXE
    Return 
    '
    DISDRW:
    DISN=FXN
    DISV#=DISN/12.5
    FXSN=DISN
    Return

-

    _HYPERBOLIC:
    Gosub SETREALTIME
    If _SHOW
       Inc PASS
       If PASS<2
          Gosub SET_PBANK
          If FX_LENGTH<2
             Goto FLSHSCR
          End If 
          CHAIN$(1)="_HYPERBOLICP"
          Gosub _OPENFXWIN
          FXN=HYN : FXSN=HYN : FXS$="%" : Gosub FXDRW
          FXRUN$="HYDRW"
          Gosub _RUNFXWIN
       End If 
       If Not REQ
          Return 
       End If 
    End If
    _HYPERBOLICP:
    Gosub SET_PBANK
    If FX_LENGTH<2 Then Goto FLSHSCR
    HMAX#=127.0
    Repeat 
       CN=Peek(FX)
       CN#=CN/256.0
       CN#=HMAX#*Htan(HYV#*CN#/HMAX#)
       CN=Int(CN#*256.0)
       Poke FX,CN
       Inc FX
    Until FX>FXE
    Return 
    '
    HYDRW:
    HYN=FXN
    HYV#=HYN/200.0
    FXSN=HYN
    Return

-

    _POLYNOMIAL:
    Gosub SETREALTIME
    If _SHOW and PLYING
       Inc PASS
       If PASS<2
          Gosub SET_PBANK
          If FX_LENGTH<2
             Goto FLSHSCR
          End If 
          CHAIN$(1)="_POLYNOMIALP"
          Gosub _OPENFXSMALLWIN
          Gosub _RUNFXWIN
       End If 
       If Not REQ
          Return 
       End If 
    End If 
    _POLYNOMIALP:
    Gosub SET_PBANK
    If FX_LENGTH<2 Then Goto FLSHSCR
    Repeat 
       CN=Peek(FX)
       Gosub FLOAT
       CN#=1.5*CN#-0.5*CN#*CN#*CN#
       Gosub UNFLOAT
       Poke FX,CN
       Inc FX
    Until FX>FXE
    Return

-

    _AND:
    Gosub SET_PBANK
    If FX_LENGTH<2 Then Goto FLSHSCR
    FX_LENGTH2=Length(CBANK)
    If FX_LENGTH2=0 Then Goto _NOCOPY
    Gosub _UNDOSET
    FX_START2=Start(CBANK)
    FX2=0
    Repeat 
       CN=Peek(FX)
       CN2=Peek(FX_START2+FX2)
       Gosub SIGN2
       CN=CN and CN2
       Inc FX2
       If FX2>FX_LENGTH2
          If _LPMIX
             FX2=0
          Else 
             FX=FXE
          End If 
       End If 
       Gosub UNSIGN
       Poke FX,CN
       Inc FX
    Until FX>FXE
    Return