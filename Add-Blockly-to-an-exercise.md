[Blockly](https://developers.google.com/blockly/) is a visual programming language available in the webPLM. It allows users to program using blocks, focusing on the algorithmic instead of the syntax.

In order to Blockly to work, we need to fulfill three steps:
- [Add the Blockly entity](Add-Blockly-to-an-exercise#add-the-blockly-entity).
- [Create a new block](Add-Blockly-to-an-exercise#create-a-new-block).
- [Create an exercise's toolbox](Add-Blockly-to-an-exercise#create-an-exercise's-toolbox), which provide the set of blocks the user can use to solve the exercise.

## Add the Blockly entity

As for other languages, we need first to add a new entity for the Blockly language. 
- In the [PLM](https://github.com/BuggleInc/PLM) sources, find the folder containing the exercise you are working on (for example ```https://github.com/BuggleInc/PLM/tree/master/src/lessons/welcome/summative```).
- Then copy ```/path/to/exercise/<yourexercise>Entity.py``` to ```/path/to/exercise/<yourexercise>Entity.blockly```
- You will then need to [add a toolbox](Add-Blockly-to-an-exercise#create-an-exercise's-toolbox) for this exercise.

## Create a new block

A block is composed from two parts:

- Its looks: its color, shape and how it can be linked to others blocks.
- The code it will generate when used.

When adding a new block, these two parts need to be specified.

### Generate the code

First you need to generate the block's code. For example, here is the block ```forward```'s code: 

- Its looks:
```javascript
Blockly.Blocks['move_forward'] = {
    init: function () {
        this.setColour(30);
        this.appendDummyInput()
            .appendField(Blockly.Msg.MOVE_FORWARD_TITLE);
        this.setPreviousStatement(true);
        this.setNextStatement(true);
        this.setTooltip(Blockly.Msg.MOVE_FORWARD_TOOLTIP);
    }
};
```
- The code it generates:
```javascript
Blockly.Python['move_forward'] = function (block) {
    var code = 'forward()\n';
    return code;
};
```

In order to generate these chunks of code, you can first use the [block factory](https://blockly-demo.appspot.com/static/demos/blockfactory/index.html) provided by Blockly. If you have grasped Blockly's structure, you can also try to write it manually.

### Where to place the block's code

Once you got the code corresponding to the block you want to add to the webPLM, you need to add it.

- First, add the code corresponding to the block's looks into a existing file in the ```/public/javascripts/blockly/blocks``` folder or into a new one.
- Then add the code generator into the according file in the ```/public/javascripts/blockly/generators/python``` folder.
- If you have created new files for your block, you need to add them both in ```/app/views/index.scala.html```  [here](https://github.com/BuggleInc/webPLM/blob/master/app/views/index.scala.html#L94).

## Create an exercise's toolbox

For each exercise, a toolbox is used to specify the set of blocks the user can use to solve it.

### A toolbox's template

A toolbox defined a list of categories, each categories being named and including a list of blocks. The file is formatted in JSON. Here is an example:

```javascript
[
    {
        "name": "Buggle",
        "blocks": [
            {
                "type": "buggle_facingWall"
            }
        ]
    },
    {
        "name": "Logic",
        "blocks": [
            {
                "type": "controls_if"
            },
            {
                "type": "newlogic_operation"
            },
            {
                "type": "logic_negate"
            }
        ]
    },
    {
        "name": "Loops",
        "blocks": [
            {
                "type": "controls_whileUntil"
            }
        ]
    },
    {
        "name": "Move",
        "blocks": [
            {
                "type": "move_forward"
            },
            {
                "type": "move_backward"
            },
            {
                "type": "turn_right"
            },
            {
                "type": "turn_left"
            },
            {
                "type": "turn_back"
            }
        ]
    },
    {
        "name": "World",
        "blocks": [
            {
                "type": "world_baggle_ground"
            },
            {
                "type": "world_baggle_pickup"
            },
            {
                "type": "world_baggle_drop"
            }
        ]
    }
]
```

### Where to place the toolbox file?

Once you write the toolbox file, you have to place it in the [PLM](https://github.com/BuggleInc/PLM) sources, in exercise's Blockly entity's folder.