# Reflection-Token
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract ReflectionToken is ERC20, Ownable {
    uint256 public taxFee = 500; // 5%
    uint256 public liquidityFee = 200; // 2%
    address public liquidityWallet;

    constructor() ERC20("BaseReflection", "BREF") {
        _mint(msg.sender, 1_000_000_000 * 10 ** decimals());
        liquidityWallet = msg.sender;
    }

    function _transfer(address from, address to, uint256 amount) internal override {
        uint256 taxAmount = (amount * taxFee) / 10000;
        uint256 liqAmount = (amount * liquidityFee) / 10000;
        uint256 sendAmount = amount - taxAmount - liqAmount;

        super._transfer(from, liquidityWallet, liqAmount);
        super._transfer(from, address(this), taxAmount); // For reflection / marketing
        super._transfer(from, to, sendAmount);
    }

    function setFees(uint256 _tax, uint256 _liq) external onlyOwner {
        taxFee = _tax;
        liquidityFee = _liq;
    }
}
