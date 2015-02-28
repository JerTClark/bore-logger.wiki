When passing a parameter from a directive using a parent scope function

    <my-directive parent-scope-function="myScopeFunction(param1, param2, paramN)></my-directive>

You can pass the parameter from the directive's controller (having set the isolate scope property using "&") by:

    $scope.parentScopeFunction({
                param1: valueToPass,
                param2: valueToPass,
                paramN: valueToPass
    });