# HexSh:Lerp(from DOUBLE, to DOUBLE, time DOUBLE)
```
 - from -> the value that the lerp starts from
 - to -> the value that that the lerps end
 - time -> the time the lerp should have until it reaches to
```

## Meta
```
DoLerp()
 - Starts the Lerping

GetValue()
 - Returns the Current Lerpstatus 
 // Returns a INTEGER

SetValue( val DOUBLE )
 - Sets to, from & current to your wishes number

SetTo( to DOUBLE )
 - Sets to, to your wishes number!
```
Example to use Lerps
```
local frame = vgui.Create("DFrame") -- The name of the panel we don't have to parent it.
frame:SetPos(100, 100) -- Set the position to 100x by 100y. 
frame:SetSize(300, 200) -- Set the size to 300x by 200y.
frame:SetTitle("Hexagon Cryptics") -- Set the title in the top left to "Derma Frame".
frame:MakePopup() -- Makes your mouse be able to move around.

local button = vgui.Create( "DButton", frame );
button:Dock( FILL );
button:DockMargin( 5, 5, 5, 5 );
button:SetText( "Im a Lerp button" );
button.LerpAlpha = HexSh:Lerp( 0, 0, 0.3 ); -- define the Lerp, the values from, to are 0 because if you need to controll the lerp do this!
button.OnCursorEntered = function( self )
    self.LerpAlpha = HexSh:Lerp( 0, 255, 0.3 ); -- sets to to 255 if the mouse enter this element! 
    self.LerpAlpha:DoLerp();  -- starts thh Lerp
end;
button.OnCursorExited = function( self ) 
    self.LerpAlpha = HexSh:Lerp( 255, 0, 0.2 ); -- sets to to 0 & from 255, because wee need a smooth onExit
    self.LerpAlpha:DoLerp(); -- starts teh Lerp
end;
button.Paint = function( self, w, h )
    if ( self.LerpAlpha )then self.LerpAlpha:DoLerp() end; -- starts the Lerp directly

    local newcol = Color(115,24,149)
    local callcol = Color(255,255,255)
    if ( self.LerpAlpha && self.LerpAlpha:GetValue() > 1 ) then -- checks if lerp start!
        draw.RoundedBox(15,0,0,w,h,Color(newcol["r"], newcol["g"], newcol["b"], self.LerpAlpha:GetValue()))
    else
        draw.RoundedBox(15,0,0,w,h,callcol)
    end
end;
```