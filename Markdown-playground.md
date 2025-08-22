
#### LaTeX equations

Inline: `$x^2 + y^2 = z^2$`: $x^2 + y^2 = z^2$

Inline: `$\frac{d}{dx} \int_{0}^{x} f(t)dt = f(x)$`: $\frac{d}{dx} \int_{0}^{x} f(t)dt = f(x)$ \
and here's another line to see how the line spacing goes when there is math with lots of symbols inline.
And Newton's second law with vectors: `$\vec{F} = m\vec{a}$`: $\vec{F} = m\vec{a}$

Block:

```
$$E=mc^2$$
```
$$E=mc^2$$

```
$$\vec{F} = m\vec{a}$$
```

$$\vec{F} = m\vec{a}$$

```
$$F=\frac{d\(mv\)}{dt}$$
```
$$F=\frac{d\(mv\)}{dt}$$


```
$$
\frac{d}{dx} \int_{0}^{x} f(t) \,dt = f(x)
$$
```
$$
\frac{d}{dx} \int_{0}^{x} f(t) \,dt = f(x)
$$


#### Text-centering test

Note that GitHub Wiki doesn't seem to observe any text-alignment instructions:

<center><p>This paragraph uses <code>&lt;center></code> tags.</center>

<p style="text-align:center">This paragraph uses <code>style="text-align:center"</code> in the paragraph tag.</p>
<p style="text-align:right">This paragraph uses <code>style="text-align:right"</code> in the paragraph tag.</p>

### Base 64 images test

(Doesn't work on github)

1\)![png tester1][pngtester1] 2\)![png tester2](data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAHoAAABkCAYAAABJhSQPAAAACXBIWXMAAAsTAAALEwEAmpwYAAADf0lEQVR42u3dW2vTYBzH8eeUPDm0adN2adeddNMpo2ObXoypsDvFd+WbEfRSUUHvxIFOEXG7UEFR5xybulO3tU3XpF4JIiJ43Pw/v+8LKP3nQ54nIaTlC2fOXGKIfAKHANAI0AjQCNAI0AjQCNAI0AjQgEaARoBGgEaARoBGgEaARoBGgAY0AjQCNAI0AjQCNAI0AjQCNKARoBGgEaARoNE/T+EQHL4SwXhsCbnrKWvHU3bdV3rHV3rPlXrPkbqppY5tYXUkVx3JZSo4Z4wxkXa7KukmKul2dDvdd+Mk9ltJ7DeTGNAHXFML+Slnu6slnVkpOfm1og5bttC/8lmp4LwtuGhbzGo40t1kFs7ogyjljNV9ZS9V3OB11Su97XUrWLqJFFtcLEdu9vmRTPSq3+vDHk2oli3k66qXWzie7V8r6AIuxogty+/KbvbxydzActmJcNVNrIYW6uloED0ay4/i9opg64GlH4yHgwe57wL6L/YhtN17k4Xh95HT8z99b0D/xBl891Rx5DDuv4D+AzW1kHMThaFnRzOD//McgP5BT0aD6N5UYYzCLID+Th/ztnPzXFSr+ypDZSZAf3MvPF/LVw/7rRKgf6NtX9nXZsvjW1krS3E+QDPGXgz64e2ZngnKMxoPfXeqMPh0NBimPqex0G3FxfXZythKSZdMmNdI6B1XWlcu9J1uauGYMrNx0OuBpS9f7JsxbW6joD+EtnvlfHXaxFVMABnQpJZrk5GNgN51pDJxTzYKuiM5v3q+epoh2tA3zkUn91zpgpkw9P3xfHWp4pZBTBj6bcXNUnwCBeivatlCXpstY1+mDn1nuucYWIlDv+z3cm+qbi9YCUO3FRe3zkZTICUOPV8L+8BJHLruKevJiWAEnMSh5ybDI6AkDr2VUfbLAR/LNnXo+Vo4AEbi0E0t5IshH9DUoRdHggiEBkA/rOWPg5A49GpBeynHD+KRh148lsUjSOrQKWfs2dHMEPiIQ28ElgM6A6Df9Ho50BkA/arfw20VdeiUM7ZW1EXQEYduaIl3uk2A3sjhQswI6PWc7YHNAOjNwAK0CdBbGUAbAb3r4RUbI6BbWtpgMwC6rbgFNgOgv/z1DyIOLdJuF2wGQNud7j7YDIB24qQNNgOgM42kCTYDoPO7+w2wGQAd1gFtBHRxuw1oE6AL2/stsBkA7cVJB2w/32c7r8DNq/e3jAAAAABJRU5ErkJggg==)

_1\) the referenced base64 block stops being parsed right at the point where 'a new chunk of image' starts, the green part `... So4Z4wxkXa7KukmKul2dDvd ...`  
2\) by passing the block directly we get the whole image_

This was tested with http://tmpvar.com/markdown.html. I don't know how it behaves on github. [The issue](https://github.com/github/markup/issues/270) has been already well discussed.

[pngtester1]:data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAHoAAABkCAYAAABJhSQPAAAACXBIWXMAAAsTAAALEwEAmpwYAAADf0lEQVR42u3dW2vTYBzH8eeUPDm0adN2adeddNMpo2ObXoypsDvFd+WbEfRSUUHvxIFOEXG7UEFR5xybulO3tU3XpF4JIiJ43Pw/v+8LKP3nQ54nIaTlC2fOXGKIfAKHANAI0AjQCNAI0AjQCNAI0AjQgEaARoBGgEaARoBGgEaARoBGgAY0AjQCNAI0AjQCNAI0AjQCNKARoBGgEaARoNE/T+EQHL4SwXhsCbnrKWvHU3bdV3rHV3rPlXrPkbqppY5tYXUkVx3JZSo4Z4wxkXa7KukmKul2dDvdd+Mk9ltJ7DeTGNAHXFML+Slnu6slnVkpOfm1og5bttC/8lmp4LwtuGhbzGo40t1kFs7ogyjljNV9ZS9V3OB11Su97XUrWLqJFFtcLEdu9vmRTPSq3+vDHk2oli3k66qXWzie7V8r6AIuxogty+/KbvbxydzActmJcNVNrIYW6uloED0ay4/i9opg64GlH4yHgwe57wL6L/YhtN17k4Xh95HT8z99b0D/xBl891Rx5DDuv4D+AzW1kHMThaFnRzOD//McgP5BT0aD6N5UYYzCLID+Th/ztnPzXFSr+ypDZSZAf3MvPF/LVw/7rRKgf6NtX9nXZsvjW1krS3E+QDPGXgz64e2ZngnKMxoPfXeqMPh0NBimPqex0G3FxfXZythKSZdMmNdI6B1XWlcu9J1uauGYMrNx0OuBpS9f7JsxbW6joD+EtnvlfHXaxFVMABnQpJZrk5GNgN51pDJxTzYKuiM5v3q+epoh2tA3zkUn91zpgpkw9P3xfHWp4pZBTBj6bcXNUnwCBeivatlCXpstY1+mDn1nuucYWIlDv+z3cm+qbi9YCUO3FRe3zkZTICUOPV8L+8BJHLruKevJiWAEnMSh5ybDI6AkDr2VUfbLAR/LNnXo+Vo4AEbi0E0t5IshH9DUoRdHggiEBkA/rOWPg5A49GpBeynHD+KRh148lsUjSOrQKWfs2dHMEPiIQ28ElgM6A6Df9Ho50BkA/arfw20VdeiUM7ZW1EXQEYduaIl3uk2A3sjhQswI6PWc7YHNAOjNwAK0CdBbGUAbAb3r4RUbI6BbWtpgMwC6rbgFNgOgv/z1DyIOLdJuF2wGQNud7j7YDIB24qQNNgOgM42kCTYDoPO7+w2wGQAd1gFtBHRxuw1oE6AL2/stsBkA7cVJB2w/32c7r8DNq/e3jAAAAABJRU5ErkJggg==

### Displaying literal HTML

Code block or `<em>inline</em>`.
Or use an HTML character entity (`&lt;`) for the leading angle bracket: &lt;tag>.
Here's the code block:

```html
<p>
This is HTML.
</p>
```
### Subscript and superscript

Here's some <sup>superscript text</sup>. And here is some <sub>subscript text</sub>. Note that ^superscript^ doesn't work, and using the tilde to demarcate subscripts is ~strikout~ markup.


### How does a table work?


### 
[Section](https://developer.mozilla.org/en-US/docs/Learn/HTML/Tables/Basics#How_does_a_table_work)

The point of a table is that it is rigid. Information is easily interpreted by making visual associations between row and column headers. Look at the table below for example and find a Jovian gas giant with 62 moons. You can find the answer by associating the relevant row and column headers.


<table>
  <tr>
   <td colspan="2" > 
   </td>
   <td><strong>Name</strong>
   </td>
   <td><strong>Mass (1024kg)</strong>
   </td>
   <td><strong>Diameter (km)</strong>
   </td>
   <td><strong>Density (kg/m3)</strong>
   </td>
   <td><strong>Gravity (m/s2)</strong>
   </td>
   <td><strong>Length of day (hours)</strong>
   </td>
   <td><strong>Distance from Sun (106km)</strong>
   </td>
   <td><strong>Mean temperature (°C)</strong>
   </td>
   <td><strong>Number of moons</strong>
   </td>
   <td><strong>Notes</strong>
   </td>
  </tr>
  <tr>
   <td rowspan="4" colspan="2" ><strong>Terrestial planets</strong>
   </td>
   <td><strong>Mercury</strong>
   </td>
   <td>0.330
   </td>
   <td>4,879
   </td>
   <td>5427
   </td>
   <td>3.7
   </td>
   <td>4222.6
   </td>
   <td>57.9
   </td>
   <td>167
   </td>
   <td>0
   </td>
   <td>Closest to the Sun
   </td>
  </tr>
  <tr>
   <td><strong>Venus</strong>
   </td>
   <td>4.87
   </td>
   <td>12,104
   </td>
   <td>5243
   </td>
   <td>8.9
   </td>
   <td>2802.0
   </td>
   <td>108.2
   </td>
   <td>464
   </td>
   <td>0
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td><strong>Earth</strong>
   </td>
   <td>5.97
   </td>
   <td>12,756
   </td>
   <td>5514
   </td>
   <td>9.8
   </td>
   <td>24.0
   </td>
   <td>149.6
   </td>
   <td>15
   </td>
   <td>1
   </td>
   <td>Our world
   </td>
  </tr>
  <tr>
   <td><strong>Mars</strong>
   </td>
   <td>0.642
   </td>
   <td>6,792
   </td>
   <td>3933
   </td>
   <td>3.7
   </td>
   <td>24.7
   </td>
   <td>227.9
   </td>
   <td>-65
   </td>
   <td>2
   </td>
   <td>The red planet
   </td>
  </tr>
  <tr>
   <td rowspan="4" ><strong>Jovian planets</strong>
   </td>
   <td rowspan="2" ><strong>Gas giants</strong>
   </td>
   <td><strong>Jupiter</strong>
   </td>
   <td>1898
   </td>
   <td>142,984
   </td>
   <td>1326
   </td>
   <td>23.1
   </td>
   <td>9.9
   </td>
   <td>778.6
   </td>
   <td>-110
   </td>
   <td>67
   </td>
   <td>The largest planet
   </td>
  </tr>
  <tr>
   <td><strong>Saturn</strong>
   </td>
   <td>568
   </td>
   <td>120,536
   </td>
   <td>687
   </td>
   <td>9.0
   </td>
   <td>10.7
   </td>
   <td>1433.5
   </td>
   <td>-140
   </td>
   <td>62
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td rowspan="2" ><strong>Ice giants</strong>
   </td>
   <td><strong>Uranus</strong>
   </td>
   <td>86.8
   </td>
   <td>51,118
   </td>
   <td>1271
   </td>
   <td>8.7
   </td>
   <td>17.2
   </td>
   <td>2872.5
   </td>
   <td>-195
   </td>
   <td>27
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td><strong>Neptune</strong>
   </td>
   <td>102
   </td>
   <td>49,528
   </td>
   <td>1638
   </td>
   <td>11.0
   </td>
   <td>16.1
   </td>
   <td>4495.1
   </td>
   <td>-200
   </td>
   <td>14
   </td>
   <td> 
   </td>
  </tr>
  <tr>
   <td colspan="2" ><strong>Dwarf planets</strong>
   </td>
   <td><strong>Pluto</strong>
   </td>
   <td>0.0146
   </td>
   <td>2,370
   </td>
   <td>2095
   </td>
   <td>0.7
   </td>
   <td>153.3
   </td>
   <td>5906.4
   </td>
   <td>-225
   </td>
   <td>5
   </td>
   <td>Declassified as a planet in 2006, but this <a href="http://www.usatoday.com/story/tech/2014/10/02/pluto-planet-solar-system/16578959/">remains controversial</a>.
   </td>
  </tr>
</table>


When done correctly, even blind people can interpret tabular data in an HTML table — a successful HTML table should enhance the experience of sighted and visually impaired users alike.


<!-- Docs to Markdown version 1.0β17 -->
