# contract43.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

// Solidity Web3 message contract
contract Contract43 {
    string public message = "Building Smart Contracts on Base";

    function setMessage(string memory _msg) public {
        message = _msg;
    }
}
