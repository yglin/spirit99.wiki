### Function

`function funcName(arg1, arg2, ..., options){}`

* arg1, arg2 ... are required arguments
* options is an object containing optional arguments

Sublime Text snippet

    <snippet>
        <content><![CDATA[function ${1:funcName} (${2:requiredArg1}, ${3:requiredArg2}, options) {
        options = typeof options === 'undefined' ? {} : options;
        options.${4:optionArg} = typeof options.${4:optionArg} === 'undefined' ? ${5:defaultValue} : options.${4:optionArg};
    };
    ]]></content>
        <tabTrigger>ygfunction</tabTrigger>
        <scope>text.plain, source.js</scope>
    </snippet>
