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