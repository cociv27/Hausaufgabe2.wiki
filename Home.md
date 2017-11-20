sub Hausaufgabe2
dim c,z,n,s as String
var z = Inputbox("Bitte geben Sie einen Text eingeben.)
c=z
do while Len(z)>0
 n=ASC(Right(z,1))+3
  if n>90
     n=n-26
  end if
  s=s+CHR(n)
  z=Right(z,Len(z)-1)
loop
Msgbox("normal:"+ c +"verschlüsselt:" +s)
end sub
