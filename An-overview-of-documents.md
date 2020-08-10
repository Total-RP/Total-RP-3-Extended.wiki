**Original version by Ovokalia**

A document is a type of Extended object that can be displayed via a workflow, allowing you to display pages containing text and images.

![Example document](https://camo.githubusercontent.com/3baccc2bc956eb7b2a4a6e22debb778e8636fda6/68747470733a2f2f6d656469612e666f72676563646e2e6e65742f6174746163686d656e74732f3230342f3531312f7475746f392e706e67)

A document is created in the same way as a regular Total RP 3 profile. You can set the size of the document, choose from a variety of backgrounds, insert images and icons, and use the link tag to add links to websites (by specifying the URL) or call [workflows](https://github.com/Total-RP/Total-RP-3-Extended/wiki/Workflows-overview) (by using the workflow name). The workflow in question has to be contained in the document, but from this workflow you can execute the "Run Workflow" effect to call workflows elsewhere in your hierarchy. **Text tags cannot be nested, doing so will result in raw HTML being displayed instead of the document.**

You can use [variable tags](https://github.com/Total-RP/Total-RP-3-Extended/wiki/Variable-tags) to make a document dynamic, by setting the value of the variable in a workflow (provided the workflow is contained in the document and the variable source is set to Object, or the document is part of a campaign and the variable source is set to Active Campaign).

![The document editor](https://i.imgur.com/pLBEgzF.png)
_On the right, the editor. On the left, the document view._

The variable value will only change when the document is next refreshed, but you can add a sequence of "Close document"/"Open document" to seamlessly refresh the document view if the workflow changing the variable is to be called while the document is displayed.

![A workflow example](https://i.imgur.com/Z24o9L1.png)
_Variable operations followed by a document view refresh._