



```
date = moment();
date.add(1, 'days').calendar();
date.add(1, 'hours').calendar();
date.add(1, 'months').calendar();
date.add(1, 'year').calendar();

date.subtract(1, 'hours').calendar();

```


```

moment.locale();         // nl
moment().format('LT');   // 14:44
moment().format('LTS');  // 14:44:45
moment().format('L');    // 14-03-2017
moment().format('l');    // 14-3-2017
moment().format('LL');   // 14 maart 2017
moment().format('ll');   // 14 mrt. 2017
moment().format('LLL');  // 14 maart 2017 14:44
moment().format('lll');  // 14 mrt. 2017 14:44
moment().format('LLLL'); // dinsdag 14 maart 2017 14:44
moment().format('llll'); // di. 14 mrt. 2017 14:44

```