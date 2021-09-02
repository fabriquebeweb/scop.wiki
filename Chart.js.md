Source : [Chart.js](https://tudip.com/blog-post/how-to-implement-chart-js-in-angular/)

Installer chart.js dans un Angular Projet :

` npm install ng2-charts chart.js  `

Importer le Chart dans son COMPONENT :

` import Chart from 'chart.js'; `

Utiliser le Chart dans le fichier html du COMPONENT :

` <canvas id="myChart" width="400" height="400"></canvas> `

Utiliser le Chart dans le COMPONENT file :

`> ngOnInit() {`

`> var ctx = document.getElementById("myChart");`

`> var myCharts = new Chart(ctx, {...});`

`> }`

