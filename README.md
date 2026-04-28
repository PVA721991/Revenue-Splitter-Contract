# Revenue-Splitter-Contract
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

contract RevenueSplitter {
    address public team;
    address public treasury;
    uint256 public teamShare = 60; // 60%

    error InvalidShare();

    event FundsSplit(uint256 teamAmount, uint256 treasuryAmount);

    constructor(address _team, address _treasury) {
        team = _team;
        treasury = _treasury;
    }

    function split() public payable {
        if (teamShare > 100) revert InvalidShare();

        uint256 teamAmount = (msg.value * teamShare) / 100;
        uint256 treasuryAmount = msg.value - teamAmount;

        payable(team).transfer(teamAmount);
        payable(treasury).transfer(treasuryAmount);

        emit FundsSplit(teamAmount, treasuryAmount);
    }

    receive() external payable {
        split();
    }
}
