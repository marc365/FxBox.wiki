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
    If FOLDN<1
       Return 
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