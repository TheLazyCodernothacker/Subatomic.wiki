# Subatomic.js Build phase

## Subatomic.js uses pre-rendering to send websites ready for interactivity.

The build is part of the render function which is in a page.mjs file. The build will render the UI on the server, but with small differences.
The build runs the render and returns the UI and variables for state at the end

`if (build) {
    console.log("returning", variables);
    return [ui, variables];
  }`

During the build phase, parts of the rendering will also be ignored due to events that can only happen on the client.

`if (typeof document !== "undefined") {
    useEffect(() => {
      console.log("use effect to run side effects");
    }, ["cookies"]);
    document.body.innerHTML = ```<body>${parseArray(ui)}</body>]\```;
    asdf.value = variables.input;
    asdf.onchange = () => {
      variables.input = asdf.value;
    };
    Object.keys(variables).forEach((a) => {
      effectVariables[a] = variables[a];
    });
  }`