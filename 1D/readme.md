var createCounter = function(n) {
    return function() {
        return n++;   // ✅ return bhi + increment bhi
    };
};
