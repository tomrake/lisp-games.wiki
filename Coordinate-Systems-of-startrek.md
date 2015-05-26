The coorinate system of the startrek game should be defined for coding/debugging purposes. From the startrek.hlp file.
```
The galaxy is divided into a 8 x 8 quadrant grid, and each quadrant is
further divided into a 8 x 8 sector grid.

You will be assigned a starting point somewhere in the galaxy to begin
your tour of duty as commander of the starship Enterprise; your
mission: to seek out and destroy the fleet of Klingon warships which
are menacing The United Federation of Planets.

You have the following commands available to you as captain of the
starship Enterprise:

\NAV\ command = warp engine control
    Course is in a circular numerical vector arrangement as shown. Integer
    and real values may be used. 
    (The course 1.5 is hafway between 1 and 2.)

      4  3  2
       . . . 
        ...	   
    5 ---*--- 1
        ...	 
       . . .
      6  7  8

    COURSE

    Values may approach 9.0, which itself is equivalent to 1.0.

    One warp factor is the size of one quadrant. Therefore, to get from
    quadrant 6,5 to 5,5, you would use course 3, warp factor 1.
```

Based on this information, we will define some screen coordinates. The course direction 1 is towards the right part of the screen. The course direction 7 is towards the bottom of the screen.

Coordinates are specifed in coordinate pairs y, x.  The direction of the coordinate system y is defined in the negative 3 direction because 6,5 to 5,5 is specified by a course of 3. Decrease of the y value in the UP/TOP direction indicates the coorindate system of y is positive down.

I make the assumption the the coordiante system x is positive in the 1 or right direction.

I make the assumption that the sector directions and quardrant directions are the same. 