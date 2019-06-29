Issues are disabled on this fork, not sure how or why but no matter.

First up it looks like the types you started with are derived from another definition?
What I did was get the scripts from the https://github.com/uber/react-vis/pull/1003 and run them
on the latest react-vs 1.11.7. I found quite a lot of missing types in the existing typedef.

I think its probably less work in the long run to generate types and go from there.

I also note the scripts generate a bunch of separate files as it breaks the modules at the end of
the the typedef out into separate files.

Though with the script generated types I immediately modified FlexiblyXYPlot to 

`export class FlexibleXYPlot<T = any> extends Component<FlexibleXYPlotProps & T> {}`

I did this because I needed to get going with types, however its a bad choice long
term for getting all the types as narrow as possible to be as useful as possible.

Eventually we want to be back at.

`export class FlexibleXYPlot extends Component<FlexibleXYPlotProps> {}`

# Current state of the react-vis types here.

I tried to follow the Definitely typed readme and wasn't able to execute tsc in the types/react-vis folder
in its current state. I get the following error not sure why at moment.

```
λ npx tsc
../react/index.d.ts:29:22 - error TS2307: Cannot find module 'csstype'.

29 import * as CSS from 'csstype';
                        ~~~~~~~~~

Found 1 error.
```

Do you understand why this error occurs ?

I also tried running 

`npm run lint react-vis` as recommended om the DT readme and i get the following error.

```
λ npm run lint react-vis

> definitely-typed@0.0.3 lint D:\Dev\tmp\DefinitelyTyped
> dtslint types "react-vis"

SyntaxError: Unexpected token ] in JSON at position 126
    at JSON.parse (<anonymous>)
    at D:\Dev\tmp\DefinitelyTyped\node_modules\dtslint\bin\util.js:19:21
    at Generator.next (<anonymous>)
    at fulfilled (D:\Dev\tmp\DefinitelyTyped\node_modules\dtslint\bin\util.js:4:58)
```

# Thank you for the feedback!

Hey, I'm not sure why Issues were disabled. They have since been enabled. Thanks for the feedback, what I've got was just thrown together yesterday after work. As usual, there is always a lot more to be done. I took the base types from [here](https://github.com/evgsil/react-vis-typings/blob/master/react-vis.d.ts) and had been combing through it to fit DefinitelyTyped PR standards. That file is what we sourced in our project. I agree with you that it's probably best to run the script that auto-generates the types going forward.

I'm not yet sure where the first error comes from, looks like something inside the react types? I've seen the second one trying to lint and have not yet been able to grok that one. I'll be able to take another crack at this when I get off work.

UPDATE 2019/06/29 13:14 GMT+10.

Some of the README.md for DefinitleyTyped doesn't seem right for testing.

See The PR I created for a restart on types https://github.com/fstylermiller/DefinitelyTyped/pull/1