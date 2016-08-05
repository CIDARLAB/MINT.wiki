# Experimental Primitives

## Reaction Chamber

Parameters: length , width

## Diamond Reaction Chamber

Parameters: channelwidth, length, width , H|V

## Taper

Tapers are constrictions on the channel which follow the following formula-

![formula](http://mathurl.com/hafx57t.png)

`(V|H) TAPER <name> maxWidthParam=<INT> taperingDegreeParam=<INT> lengthParam=<INT>  `

taperStat
    :   orientation=('V'|'H') 'TAPER' ufnames taperStatParams ';'
    ;

taperStatParams
    :   (taperStatParam)+
    ;



taperStatParam
    :   maxWidthParam
    |   taperingDegreeParam   
    |   lengthParam
    ;


