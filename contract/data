// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

/*
 * Simple Patient Vitals Record System
 * -----------------------------------
 * Features:
 * - Store and update patient vital signs on-chain
 * - Each patient identified by a unique ID (like a hospital ID)
 * - Only the owner (deployer) can add or update records
 * - Anyone can read patient vitals
 */

contract PatientVitals {
    // Define who can add/update data
    address public owner;

    // Structure to hold vital details
    struct Vitals {
        string name;
        uint256 heartRate;
        uint256 temperature;
        uint256 bloodPressure;
        uint256 lastUpdated; // timestamp
    }

    // Mapping patientID => Vitals
    mapping(uint256 => Vitals) public patientRecords;

    // Event to log updates
    event VitalsUpdated(uint256 indexed patientId, string name, uint256 timestamp);

    // Constructor - set contract deployer as owner
    constructor() {
        owner = msg.sender;
    }

    // Modifier to restrict access
    modifier onlyOwner() {
        require(msg.sender == owner, "Not authorized");
        _;
    }

    // Function to add or update patient vitals
    function updateVitals(
        uint256 _patientId,
        string memory _name,
        uint256 _heartRate,
        uint256 _temperature,
        uint256 _bloodPressure
    ) public onlyOwner {
        patientRecords[_patientId] = Vitals({
            name: _name,
            heartRate: _heartRate,
            temperature: _temperature,
            bloodPressure: _bloodPressure,
            lastUpdated: block.timestamp
        });

        emit VitalsUpdated(_patientId, _name, block.timestamp);
    }

    // Function to view patient vitals
    function getVitals(uint256 _patientId)
        public
        view
        returns (
            string memory name,
            uint256 heartRate,
            uint256 temperature,
            uint256 bloodPressure,
            uint256 lastUpdated
        )
    {
        Vitals memory v = patientRecords[_patientId];
        return (v.name, v.heartRate, v.temperature, v.bloodPressure, v.lastUpdated);
    }
}
