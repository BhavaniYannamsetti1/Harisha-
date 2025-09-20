// Function to convert value string in given base to decimal integer
function baseToDecimal(base, valueStr) {
    return parseInt(valueStr, parseInt(base));
}

// Function to find constant term C of polynomial
function findConstantTerm(rootsDict, k) {
    let m = k - 1; // degree of polynomial

    // Extract roots
    let roots = [];
    for (const key in rootsDict) {
        if (key === "n" || key === "k") continue;
        const base = rootsDict[key].base;
        const value = rootsDict[key].value;
        const decVal = baseToDecimal(base, value);
        roots.push(decVal);
    }

    // Use first m roots to calculate product
    roots = roots.slice(0, m);

    let product = 1;
    for (const r of roots) {
        product *= r;
    }

    // Calculate constant term C = (-1)^m * product
    const C = (m % 2 === 0) ? product : -product;
    return C;
}

// Example usage:
const inputData = {
    "n": 4,
    "k": 3,
    "1": { "base": "10", "value": "4" },
    "2": { "base": "2", "value": "111" },
    "3": { "base": "10", "value": "12" },
    "6": { "base": "4", "value": "213" }
};

const constantTerm = findConstantTerm(inputData, inputData.k);
console.log("Constant term C:", constantTerm);
