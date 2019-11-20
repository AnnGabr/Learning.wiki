## Hexagonal architecture

- the essence is that the application is broken up into two regions: `inside and outside`
- `inside` region contains all of the `domain concepts`
- `outside` region contains the `interactions with the outside world` (UIs, databases, third-party integrations, etc)
- `outside depends on the inside`

The 2end figure:
![](https://www.codingthearchitecture.com/images/2016/20160425-architectural-styles.png)