## [Hexagonal architecture](https://tpierrain.blogspot.com/2016/04/hexagonal-layers.html)

- the essence is that the application is broken up into two regions: `inside and outside`
- `inside` region contains all of the `domain concepts`
- `outside` region contains the `interactions with the outside world` (UIs, databases, third-party integrations, etc)
- `outside depends on the inside`

**The 2end figure:**
![](https://www.codingthearchitecture.com/images/2016/20160425-architectural-styles.png)

`Adapters` shoul be `separated from each other` and every adapter should `depend just on the port it uses/implements`

![](https://3.bp.blogspot.com/-rBVyNpy23LM/Vx1WKnOk4eI/AAAAAAAAAVg/JCPLxR6FMmMovBFeriSe3SCd6WhuwQG5ACLcB/s400/Capture%2Bd%25E2%2580%2599e%25CC%2581cran%2B2016-04-25%2Ba%25CC%2580%2B00.34.38.png)
![](https://3.bp.blogspot.com/-aFaNM9TK9XA/Wk07VFPzj_I/AAAAAAAAAYM/Gr36CBqjykADiNYkuA0YDPzvSyh-VZupQCLcBGAs/s400/Screen%2BShot%2B2018-01-03%2Bat%2B21.20.47.png)
![](https://3.bp.blogspot.com/-T2rddLFKjgU/Wk07mO6FRZI/AAAAAAAAAYQ/CVhSwWIipqUnHkhpgGUvDINBTAp2cO2hgCLcBGAs/s400/Screen%2BShot%2B2018-01-03%2Bat%2B21.22.16.png)

![](https://4.bp.blogspot.com/-pWUFlbiZUAI/Vx1XdepeCLI/AAAAAAAAAV4/unTNxfFZwUkiBHWFAMP29qfLzYRoKNOYwCLcB/s400/layer.png)
![](https://1.bp.blogspot.com/-MUaeI_CkyPQ/Vx1XfvjrSpI/AAAAAAAAAV8/Mi8bgGjE5KkrVZSUJNxJxMnGnX6Up_mAwCLcB/s400/hexagonal.png)